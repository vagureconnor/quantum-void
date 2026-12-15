<div align="center">

<img src="logo.svg" alt="Quantum Void" width="900">

# Quantum Void

**用手势隔空操控 10 万粒子构成的几何核心。**

[![Three.js](https://img.shields.io/badge/Three.js-r128-black?style=flat-square&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![MediaPipe Hands](https://img.shields.io/badge/MediaPipe-Hands-00aaaa?style=flat-square)](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker)
[![Particles](https://img.shields.io/badge/Particles-100K-00ffff?style=flat-square&labelColor=010103)](https://vagureconnor.github.io/quantum-void/)
[![WebGL](https://img.shields.io/badge/WebGL-Gesture_Control-010103?style=flat-square&labelColor=333333)](https://vagureconnor.github.io/quantum-void/)

### ▶ [在线演示：vagureconnor.github.io/quantum-void](https://vagureconnor.github.io/quantum-void/)

> 需要摄像头授权，建议用桌面版 Chrome 打开。开局先在镜头前**握拳保持 1.5 秒**，解锁说明面板后即可开始。

</div>

---

Quantum Void 是一个单文件的手势粒子实验：摄像头识别你的手，屏幕中央由 100,000 个青色粒子组成的几何核心随之旋转、缩放、增减密度，并在六种形态之间流畅形变。没有鼠标，没有触摸——全程隔空用手控制。

## 六种核心形态

握拳再张开，即可依次切换到下一种形态，粒子会逐个插值迁移过去：

| 形态 | 英文名 | 生成方式 |
| --- | --- | --- |
| 同心球 | Concentric Spheres | 粒子按球面均匀采样分布在多层半径上，内层更密 |
| 嵌套立方体 | Nested Cubes | 粒子落在四层大小不同的立方体表面，带微小厚度抖动打散共平面过亮 |
| 正二十面体网格 | Icosahedron Grid | 在正二十面体 20 个三角面上采样，按四层缩放叠成多层网格 |
| 正六百胞体投影 | 600-Cell Projection | 现场用偶排列群推导正六百胞体的 120 个四维顶点、筛出边骨架，粒子沿边采样（部分锚定顶点、余弦聚拢）后投影到三维 |
| 星型超椭球 | Astroid Star | 用三次方余弦参数方程生成带尖角的星型曲面，多层叠加 |
| 黑洞 | Gargantua Blackhole | 三部分拼成：扁平的吸积盘、竖直的引力透镜环、中央的致密核心 |

## 手势操作

| 手势 | 动作 |
| --- | --- |
| ✊ 握拳保持 1.5 秒 | 解锁 / 关闭说明面板（开局第一步） |
| ✌️ 双指左右滑动 | 定轴自转 |
| ☝️ 单指左右滑动 | 调节粒子密度（1,000 – 100,000） |
| ✊ 握拳 ➔ ✋ 张开 | 切换核心形态 |
| ✋ 张开 ➔ ✊ 握拳并保持 | 呼出说明菜单 |
| ✋ 手掌上下左右移动 | 全向自由旋转 |
| ✋ 手掌前后移动 | 控制画面缩放（靠手掌在画面中的大小判断距离） |

左上角 HUD 实时显示当前状态：`CORE` 是识别到的手势，`SHAPE` 是当前形态名，`DENSITY` 是一条粒子密度进度条。

## 运行方式

- **在线演示（推荐）**：直接打开上面的 GitHub Pages 链接，允许摄像头权限即可。
- **本地运行**：整个项目就是一个 `index.html`，零构建、零安装。但它通过 CDN 加载 Three.js 与 MediaPipe，且摄像头 API 要求页面运行在 HTTPS 或 `localhost` 环境——直接双击用 `file://` 打开时，摄像头会被浏览器拦截。本地玩请起一个静态服务器，例如在项目目录执行 `python3 -m http.server`，再访问 `http://localhost:8000`。

## 隐私

摄像头画面只在你本地浏览器里处理，用于手部关键点识别，不上传到任何服务器。本项目没有后端。

## 已知局限

- 没有鼠标 / 触摸兜底控制：没摄像头就玩不了，识别不到手时画面只会保持当前状态。
- 100,000 个粒子对低端设备有压力；移动端已自动降低像素比（上限 1.5）和摄像头分辨率（320×240），但帧率仍取决于设备性能。
- 依赖 CDN（Three.js、MediaPipe），断网或 CDN 不可达时页面无法启动。
- 手势识别效果受光线、背景和手与镜头的距离影响。

<details>
<summary><b>技术实现要点</b></summary>

<br>

- **渲染**：Three.js r128 的 WebGL 粒子系统（`THREE.Points`），100,000 个粒子共用一块 BufferGeometry；粒子贴图是 Canvas 现场生成的径向辉光，配合加色混合（AdditiveBlending）叠出青色光晕，缩放时同步调整不透明度与点大小避免爆白。
- **形态形变**：六种形态的位置预先全部算好存成 Float32Array，切换时每帧把当前坐标向目标形态插值，粒子像流体一样迁移。
- **手势识别**：MediaPipe Hands 输出 21 个手部关键点，自定义姿势分类器只看食指 / 中指 / 无名指 / 小指指尖到手腕的距离来区分单指、双指、握拳、张开，再用 5 帧众数投票 + 单指稳定帧门槛防闪烁误判。
- **防抖**：手部位移走 EMA 双级滤波；缩放信号（手掌宽度）过三帧中值滤波剔除单帧突变，再加单帧步长限幅和自适应追赶滤波；单指调密度时缩放继承之前的物理速度并以阻尼滑行，避免松手瞬间画面跳变。
- **旋转**：目标姿态用四元数累积，渲染时 slerp 平滑追赶，全向旋转不丢轴、不翻转。
- **帧调度**：上一帧手势解算没结束就不送新帧进 MediaPipe，防止任务堆积卡死。

</details>

## 技术栈

- [Three.js](https://threejs.org/) r128 — WebGL 粒子渲染
- [MediaPipe Hands](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) — 手部关键点识别
- 原生 HTML / CSS / JavaScript — 单文件，零构建

---

<div align="center">

**@CC**

</div>
