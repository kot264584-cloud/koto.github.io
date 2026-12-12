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

计算机专业在读，专注实时渲染与二次元角色表现。独立完成 UE5 角色 NPR 材质体系的构建——拆分为 7 个可复用 Material Function，覆盖面部 SDF、头发各向异性、皮肤 Wrap＋Ramp、布料 GGX、眼睛视差、Inverted-Hull 描边与深度边缘光。

同时具备二次元角色设计与插画能力，能同时理解渲染实现与美术需求，在「技术可行性」与「画面表现力」之间做取舍。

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

<div class="ab">
  <figure><img src="02-sdf-back.webp" alt="光位 −90°"><figcaption>光位 −90°</figcaption></figure>
  <figure><img src="03-sdf-left.webp" alt="光位 0°"><figcaption>光位 0°</figcaption></figure>
  <figure><img src="04-sdf-front.webp" alt="光位 +90°"><figcaption>光位 +90°</figcaption></figure>
</div>

**问题**：用 N·L 直接计算面部阴影时，眼窝、鼻梁、下巴的凹凸会让明暗交界线碎裂成多块，且随光照角度跳变。

**方案**：利用 SDF 贴图，运用光照水平角度（`atan2` 映射至 0–1）与阈值做 `smoothstep` 比较；单侧贴图 + 镜像处理覆盖 ±90°。

**结果**：光从任意角度扫过，阴影边界始终沿同一条曲线平移，形状与美术设定一致，不受模型法线质量影响。

## 头发 · Kajiya-Kay 各向异性高光

<div class="ab">
  <figure><img src="05-kk-before.webp" alt="普通高光"><figcaption>BEFORE · 普通高光</figcaption></figure>
  <figure><img src="06-kk-after.webp" alt="Kajiya-Kay"><figcaption>AFTER · Kajiya-Kay</figcaption></figure>
</div>

**问题**：Blinn-Phong 的 N·H 在发束上只能得到点状高光；发束本质是细圆柱，表面法线绕轴连续变化，单点法线无法描述。

**方案**：利用副切线计算出环头发模型的「天使环」高光带，再通过 shift 扰动 + 高光遮罩，实现发丝高光效果；同时加入上下视角角度钳制，限制高光上下浮动范围，同时避免极端角度下的高光形状崩盘。

**结果**：高光呈沿发丝走向的连续光带；转动视角时高光沿发丝滑动，而非整体闪烁。

## 皮肤 · Wrap Lighting ＋ Ramp 色阶

![皮肤](07-skin.webp)

**问题**：Lambert 的 `max(0, N·L)` 会在半明半暗处直接截断，二次元皮肤出现「死黑」，失去通透感。

**方案**：Wrap Lighting 把 N·L 抬升并重映射，让暗部保留基础亮度；再经 Ramp 查表得到三段色温——亮部暖、中间调偏冷、暗部回暖。

**结果**：明暗过渡柔和，暗部不再是纯黑而是带冷调的灰紫，接近二次元原画的手绘阴影。

## 布料 · 两套高光方案

<div class="ab">
  <figure><img src="08-cloth-aniso.webp" alt="各向异性"><figcaption>各向异性 · 丝绸</figcaption></figure>
  <figure><img src="09-cloth-ggx.webp" alt="GGX"><figcaption>GGX · 皮革</figcaption></figure>
</div>

**各向异性**：对半程向量做等面积空间扭曲：`stretch = exp2(2a)`，切线方向除以 stretch、副切线方向乘 stretch，行列式恒为 1 以保持能量与峰值不变。

**GGX**：标准微表面模型，D 项采用 GGX 分布，配合 Smith 几何遮蔽；用于皮革、金属等需要真实反射的方向。

**取舍**：两种方案按材质语义分配：丝绸 / 缎面走各向异性（高光被拉成条），皮革 / 金属走 GGX（高光集中反射）。

## 眼睛 · Parallax Occlusion Mapping

<div class="ab">
  <figure><img src="10-eye-before.webp" alt="平坦虹膜"><figcaption>BEFORE · 平坦虹膜</figcaption></figure>
  <figure><img src="11-eye-after.webp" alt="瞳孔凹陷"><figcaption>AFTER · 瞳孔凹陷</figcaption></figure>
</div>

**问题**：虹膜是平面圆片，正视时正常，视角稍偏就显得「贴纸」，瞳孔缺乏深度。

**方案**：用 POM 沿视线在高度图内步进求交：切线空间分步 ray-march ＋ 二分细化，输出偏移后的 UV；配合虹膜径向渐变与第二层高光。

**结果**：视角变化时瞳孔产生视差位移，形成真实凹陷感；高光分层叠加后接近原作的「玻璃质感」。

## 描边 ＆ 深度边缘光

![深度检测等距边缘光](12-rim.webp)

**描边**：复用角色模型沿法线外扩生成第二 Pass，独立 outline 材质，仅渲染背面（`TwoSidedSign` 控不透明度）；线宽与颜色全参数化。

**边缘光**：基于 SceneDepth 做边缘检测，而非菲涅尔；因此线宽只与深度差有关，与剪影曲率无关——发丝等细结构处不会变细。

**取舍**：菲涅尔方案便宜但在复杂剪影上断断续续；深度方案成本更高，但轮廓线粗细统一，更接近手绘。

## 材质性能优化

<table class="spec">
  <tr><th>指标</th><th>优化前</th><th>优化后</th><th>变化</th></tr>
  <tr><td>PS 指令数（DX SM6）</td><td class="num">335</td><td class="num">248</td><td class="num good">−26%</td></tr>
  <tr><td>纹理采样器</td><td class="num">7</td><td class="num">5</td><td class="num good">−29%</td></tr>
  <tr><td>纹理查询次数</td><td class="num">7</td><td class="num">6</td><td class="num good">−14%</td></tr>
  <tr><td>VS 指令数（骨骼网格）</td><td class="num">314</td><td class="num">314</td><td class="num">—</td></tr>
  <tr><td>Shader 变体数</td><td class="num">46</td><td class="num">46</td><td class="num">—</td></tr>
</table>

![平台数据](13-perf.png)

**优化手段**：删除画面效果影响小且开销大的材质节点；用 Static Switch 关闭布料用不到的分支；低次幂运算替换为乘法（`pow(x,2)` → `x·x`）；参数全部外置至 Material Instance，材质图不再改动。

## 游戏场景特效还原

![星空天空盒 ＋ 体积云壳 ＋ 地面光效](14-scene.webp)

**还原方法**：五步——常量语义还原 → 剔除死代码（约 60%）→ 还原矩阵 / 常量 → 提取参数 → 写引擎实现。

**天空盒**：球面法线重建 UV（azimuth / height），多层云以不同速度滚动形成视差；一维渐变 LUT 按高度采样。

**云壳**：power-of-power：`pow(pow(t,4), 5−4d)`，指数随扰动在 20→4 间变化，一个参数同时控制软硬与疏密。

## 美术

<div class="ab art">
  <figure><img src="15-art-1.webp" alt="角色设计"><figcaption>角色设计 · 完成图</figcaption></figure>
  <figure><img src="16-art-2.webp" alt="角色设计"><figcaption>角色设计 · 完成图</figcaption></figure>
  <figure><img src="17-art-3.webp" alt="线稿练习"><figcaption>线稿练习</figcaption></figure>
</div>

## 说明

模型来源为社区模型，版权归原著作权人，仅用于技术研究与作品展示。本人负责材质框架设计、Shader 实现、资产管线适配、灯光与渲染表现。

---

**联系**　[kot264584@gmail.com](mailto:kot264584@gmail.com)　｜　[GitHub](https://github.com/kot264584-cloud)　｜　[Pixiv](https://www.pixiv.net/users/84922710)