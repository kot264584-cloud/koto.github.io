---
title: "二次元角色 NPR 渲染材质体系（UE5）"
date: 2026-12-12
draft: false
description: "基于 Unlit 的角色 NPR 材质框架：SDF 面部阴影、Kajiya-Kay 各向异性高光、Wrap + Ramp 皮肤、GGX / 各向异性布料、Parallax Occlusion 眼睛、Inverted-Hull 描边与深度边缘光。"
cover:
  image: "01-cover.webp"
  alt: "锁瞑 · UE5 NPR 角色渲染"
  caption: "锁瞑 · UE5 NPR 材质体系"
tags: ["UE5", "NPR", "Shader", "角色渲染", "技术美术"]
ShowToc: true
TocOpen: true
ShowReadingTime: false
portfolio: true
---

## 概览

一套完全基于 **Unlit** 的角色渲染框架。7 个可复用 Material Function，参数全量外置至 Material Instance，覆盖面部、头发、皮肤、布料、眼睛、描边六个模块。

因为不走引擎光照，所有明暗都由材质自己算——好处是完全可控，代价是每一处效果都得自己写。

| 模块 | 用到的技术 |
|---|---|
| 面部 | SDF 阈值贴图阴影 |
| 头发 | Kajiya-Kay 双叶各向异性高光 |
| 皮肤 | Wrap Lighting 与 Ramp 色阶 |
| 布料 | 等面积空间扭曲各向异性 / 标准 GGX |
| 眼睛 | Parallax Occlusion Mapping |
| 描边 | Inverted-Hull 双 Pass |
| 边缘光 | SceneDepth 深度边缘检测 |
| 光照 | Material Parameter Collection + 蓝图驱动 |

## 面部 · SDF 阈值阴影

<p class="lead">光从任意角度扫过，阴影边界始终沿同一条曲线平移——形状由美术画，不由模型法线决定。</p>

<div class="ab">
  <figure><img src="02-sdf-back.webp" alt="光位 −90°"><figcaption>光位 −90°</figcaption></figure>
  <figure><img src="03-sdf-left.webp" alt="光位 0°"><figcaption>光位 0°</figcaption></figure>
  <figure><img src="04-sdf-front.webp" alt="光位 +90°"><figcaption>光位 +90°</figcaption></figure>
</div>

**问题**：用 `N·L` 直接计算面部阴影时，眼窝、鼻梁、下巴的凹凸会让明暗交界线碎裂成多块，而且随光照角度跳变。

**方案**：离线烘焙一张阈值图，每个像素记录「从多少度开始进阴影」。运行时取光照的水平角度（`atan2` 映射到 0–1），与阈值做 `smoothstep` 比较；单侧贴图 + 镜像处理覆盖 ±90°。

**结果**：阴影边界始终是连续的曲线，与模型法线质量无关。

## 头发 · Kajiya-Kay 各向异性高光

<p class="lead">高光不再是点，而是沿发丝走向的一条光带。</p>

<div class="ab">
  <figure><img src="05-kk-before.webp" alt="普通高光"><figcaption>BEFORE · Blinn-Phong</figcaption></figure>
  <figure><img src="06-kk-after.webp" alt="Kajiya-Kay"><figcaption>AFTER · Kajiya-Kay</figcaption></figure>
</div>

**问题**：`N·H` 在发束上只能得到一个点状高光。但发束本质是细圆柱，表面法线绕轴连续变化，用单一法线根本描述不了。

**方案**：改用切线驱动的 sin(T,H)^n。双叶模型把主光带与副光带用 shift（+0.1 / −0.25）分开，再补上原实现里缺失的 `dirAtten`，消除背面的双高光伪影。

**结果**：高光成为沿发丝滑动的光带，转动视角时是流动的，而不是整体闪烁。

## 皮肤 · Wrap Lighting + Ramp 色阶

<p class="lead">暗部不再死黑，而是带冷调的灰紫——接近二次元原画的手绘阴影。</p>

![皮肤](07-skin.webp)

**问题**：Lambert 的 `max(0, N·L)` 会在半明半暗处直接截断，二次元皮肤一旦死黑就失去通透感。

**方案**：Wrap Lighting 把 `N·L` 抬升并重映射，让暗部保留基础亮度；再经 Ramp 查表得到三段色温——亮部暖、中间调偏冷、暗部回暖。

**结果**：明暗过渡柔和，暗部有颜色而不是纯黑。

## 布料 · 两套高光方案

<p class="lead">丝绸走各向异性，皮革走 GGX——按材质语义分配。</p>

<div class="ab">
  <figure><img src="08-cloth-aniso.webp" alt="各向异性"><figcaption>各向异性 · 丝绸</figcaption></figure>
  <figure><img src="09-cloth-ggx.webp" alt="GGX"><figcaption>GGX · 皮革</figcaption></figure>
</div>

**各向异性**：对半程向量做等面积空间扭曲——`stretch = exp2(2a)`，切线方向除以 `stretch`、副切线方向乘 `stretch`。**行列式恒为 1**，所以能量与峰值都不变，只是形状被拉成条。

**GGX**：标准微表面模型，D 项采用 GGX 分布，配合 Smith 几何遮蔽。用于皮革、金属这类需要真实反射的方向。

## 眼睛 · Parallax Occlusion Mapping

<p class="lead">视角一变，瞳孔会跟着位移，形成真实的凹陷感。</p>

<div class="ab">
  <figure><img src="10-eye-before.webp" alt="平坦虹膜"><figcaption>BEFORE · 平坦虹膜</figcaption></figure>
  <figure><img src="11-eye-after.webp" alt="瞳孔凹陷"><figcaption>AFTER · POM</figcaption></figure>
</div>

**问题**：虹膜是一张平面圆片，正视时正常，视角稍偏就像贴纸，瞳孔毫无深度。

**方案**：用 POM 沿视线在高度图里步进求交——切线空间分步 ray-march，再加二分细化，输出偏移后的 UV。配合虹膜径向渐变与第二层高光叠加。

**结果**：视角变化时瞳孔产生视差位移，高光分层后接近原作的玻璃质感。

## 描边与深度边缘光

<p class="lead">描边用复用的模型外扩，边缘光靠深度差——线宽与剪影复杂度无关。</p>

![深度边缘光](12-rim.webp)

**描边**：复用角色模型沿法线外扩生成第二 Pass，独立 outline 材质，只渲染背面（`TwoSidedSign` 控制不透明度），线宽与颜色全参数化。

**边缘光**：基于 `SceneDepth` 做边缘检测，而不是菲涅尔。所以线宽只与深度差有关，与剪影曲率无关——发丝这类细结构处不会变细。

**取舍**：菲涅尔方案便宜，但在复杂剪影上断断续续；深度方案成本更高，但轮廓线粗细统一，更接近手绘。

## 性能优化

<p class="lead">M_Cloth：PS 指令数 335 → 248（−26%），采样器 7 → 5（−29%）。</p>

<table class="spec">
  <tr><th>指标</th><th>优化前</th><th>优化后</th><th>变化</th></tr>
  <tr><td>PS 指令数（DX SM6）</td><td class="num">335</td><td class="num">248</td><td class="num good">−26%</td></tr>
  <tr><td>纹理采样器</td><td class="num">7</td><td class="num">5</td><td class="num good">−29%</td></tr>
  <tr><td>纹理查询次数</td><td class="num">7</td><td class="num">6</td><td class="num good">−14%</td></tr>
  <tr><td>VS 指令数（骨骼网格）</td><td class="num">314</td><td class="num">314</td><td class="num">—</td></tr>
  <tr><td>Shader 变体数</td><td class="num">46</td><td class="num">46</td><td class="num">—</td></tr>
</table>

![平台数据](13-perf.png)

**做法**：删除画面影响小但开销大的材质节点；用 Static Switch 关掉布料用不到的分支；低次幂运算换成乘法（`pow(x,2)` → `x·x`）；参数全部外置到 Material Instance，材质图不再改动。

## 场景特效还原

<p class="lead">从游戏 shader 的反编译产物里，把 5 个场景特效还原到 UE。</p>

![场景](14-scene.webp)

**方法**：五步——常量语义还原 → 剔除死代码（约 60%）→ 还原矩阵与常量 → 提取参数 → 写引擎实现。

**天空盒**：球面法线重建 UV（azimuth / height），多层云以不同速度滚动形成视差，一维渐变 LUT 按高度采样。

**云壳**：`pow(pow(t,4), 5−4d)`，指数随扰动在 20 到 4 之间变化——一个参数同时控制软硬与疏密。

## 美术

<p class="lead">渲染判断的最后一关不是「算得对不对」，而是「好不好看」。</p>

<div class="ab art">
  <figure><img src="15-art-1.webp" alt="角色设计"><figcaption>角色设计 · 完成图</figcaption></figure>
  <figure><img src="16-art-2.webp" alt="角色设计"><figcaption>角色设计 · 完成图</figcaption></figure>
  <figure><img src="17-art-3.webp" alt="线稿练习"><figcaption>线稿练习</figcaption></figure>
</div>

一条明暗交界线该硬还是该软、高光该聚还是该散、暗部该偏冷还是偏暖——这些决定依赖的是 2D 造型经验，不是数学。所以做 NPR 时，我能直接对着原画判断材质是否还原到位，不需要等美术反馈。

## 说明

模型来源为社区模型，版权归原著作权人，仅用于技术研究与作品展示。本人负责材质框架设计、Shader 实现、资产管线适配、灯光与渲染表现。

---

**联系**　[kot264584@gmail.com](mailto:kot264584@gmail.com)　｜　[GitHub](https://github.com/kot264584-cloud)　｜　[Pixiv](https://www.pixiv.net/users/84922710)
