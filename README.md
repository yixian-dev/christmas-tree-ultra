
<div align="center">

# 🎄 Christmas Tree Ultra

### 星光圣诞树 · 银河雪夜

*An Immersive Interactive Christmas Experience*

*以粒子为笔，以星河为幕，将圣诞浪漫藏进代码。*
<a href="https://yixian-dev.github.io/christmas-tree-ultra/">
  <img src="./preview.png" width="100%" alt="Christmas Tree Ultra Preview">
</a>
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=three.js&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL-990000?style=for-the-badge&logo=webgl&logoColor=white)

![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Deployed-238636?style=flat-square&logo=github)
![Single File](https://img.shields.io/badge/Architecture-Single%20HTML-gold?style=flat-square)
![Version](https://img.shields.io/badge/Version-1.0.0-blue?style=flat-square)

<br>

[![Live Demo](https://img.shields.io/badge/🎄_LIVE_DEMO-立即体验-146B3A?style=for-the-badge)](https://yixian-dev.github.io/christmas-tree-ultra/)

**愿每一颗星光，都能照亮属于你的冬夜。**

</div>

---

## ✨ About · 项目简介

Christmas Tree Ultra is an immersive, interactive Christmas-themed web experience that combines real-time particle rendering, dynamic lighting, procedural visual effects and audio-reactive interactions.

这是一个融合实时三维粒子渲染、动态光影、音频交互与数字艺术的圣诞主题网页作品。

项目不仅是一棵圣诞树，更是一场可以探索、交互和自由定制的数字星空体验。

无需安装应用，无需复杂环境配置，仅通过浏览器即可开启这场冬日星光之旅。

---

## 🌌 Features · 核心特性

| Feature | Description |
| :--- | :--- |
| 🎄 3D Particle Tree | 实时三维粒子圣诞树与动态点亮效果 |
| 🌌 Galaxy & Aurora | 银河星空、实时极光与星云背景 |
| ❄️ Snowflake World | 可探索的雪花冰晶世界 |
| 💎 Shape Morphing | 圣诞树、立体心、星系、双螺旋与超新星形态切换 |
| 🎨 Dynamic Themes | 多种视觉主题与动态色彩切换 |
| 🎵 Audio Reactive | 圣诞八音盒、音频频谱及麦克风实时律动 |
| 🧲 Particle Physics | 涡旋排斥、引力黑洞与粒子冲击波 |
| 🎆 Visual Effects | 烟花、流星雨、光学星芒与灯光秀 |
| 📷 Photo Gallery | 交互式照片展示与自定义照片替换 |
| ✍️ Personalized Wishes | 自定义祝福语与粒子文字效果 |
| 🎁 Gift Export | 生成并导出专属 HTML 礼物页面 |
| 🎬 Cinema Mode | 沉浸式纯享体验 |

---

## 🎮 Interaction · 交互指南

Explore the scene using your mouse, touch gestures or keyboard shortcuts.

通过鼠标、触屏操作及键盘快捷键探索数字圣诞世界。

| Shortcut | Action |
| :---: | :--- |
| `1` | 圣诞树 / Christmas Tree |
| `2` | 立体心 / 3D Heart |
| `3` | 星系 / Galaxy |
| `4` | 双螺旋 / Double Helix |
| `5` | 超新星 / Supernova |
| `P` | 切换视觉主题 / Switch Theme |
| `F` | 触发烟花 / Fireworks |
| `M` | 召唤流星雨 / Meteor Shower |
| `B` | 粒子冲击波 / Shockwave |
| `H` | 纯享模式 / Cinema Mode |

更多交互功能可通过网页内的控制面板进行设置。

---

## 🛠️ Technical Architecture · 技术架构

| Technology | Application |
| :--- | :--- |
| HTML5 | 页面结构与资源集成 |
| CSS3 | 视觉样式、布局与界面动画 |
| JavaScript | 交互逻辑与动画控制 |
| Three.js | 三维场景与粒子渲染 |
| WebGL | GPU 加速实时图形渲染 |
| GLSL | 自定义着色器与程序化视觉特效 |
| Canvas API | 二维图形与兼容性渲染 |
| Web Audio API | 音频播放、分析与实时律动 |
| GitHub Pages | 静态网页托管与自动部署 |

### Rendering Pipeline

```mermaid
flowchart TD
    A[User Interaction] --> B[JavaScript Engine]
    C[Audio Input] --> D[Audio Analysis]
    D --> B
    B --> E[Particle System]
    B --> F[Visual Effects]
    E --> G[WebGL / GLSL]
    F --> G
    G --> H[Real-time Rendering]
    E --> I[Canvas Fallback]
    I --> H
    H --> J[Interactive Experience]
```

---

## 🚀 Getting Started · 快速开始

### Online Experience · 在线体验

Visit:

https://yixian-dev.github.io/christmas-tree-ultra/

### Local Experience · 本地体验

Clone this repository:

```bash
git clone https://github.com/yixian-dev/christmas-tree-ultra.git
```

Then open `index.html` in your browser.

也可以直接下载 `index.html` 文件，使用现代浏览器打开。

### Project Structure · 项目结构

```text
christmas-tree-ultra/
├── index.html     # Complete interactive web application
└── README.md      # Project documentation
```

The project adopts a single-file HTML architecture, integrating its core rendering, interaction logic and embedded resources into one portable webpage.

项目采用单文件 HTML 架构，无需额外的构建流程或后端服务器。

---

## ⚡ Compatibility · 兼容性说明

- 推荐使用 Chrome、Edge 等现代浏览器。
- 建议开启浏览器硬件加速，以获得更好的实时渲染效果。
- 不同设备的 GPU 性能可能影响动画流畅度。
- 麦克风律动功能需要用户授权，并在 HTTPS 或其他受支持的安全环境下使用。
- 部分图形效果会根据浏览器支持情况进行兼容性处理。

---

## 💡 Design Philosophy · 设计理念

> Technology is not only about functionality,
> but also about creating moments worth remembering.

技术不应仅仅服务于功能，也可以成为表达情感与创造浪漫的方式。

希望通过代码、数学、光影与交互，让冰冷的数字世界拥有一点温度。

---

## 📄 License & Credits · 许可与致谢

Third-party libraries, fonts and other incorporated resources remain subject to their respective licenses.

第三方库、字体及相关资源遵循各自的许可协议，具体许可声明请参阅源码。

---

## 👨‍💻 Author · 作者

<div align="center">

**YIxian**

*Code · Technology · Creativity*

[![GitHub](https://img.shields.io/badge/GitHub-yixian--dev-181717?style=for-the-badge&logo=github)](https://github.com/yixian-dev)

---

If you enjoy this project, feel free to give it a ⭐.

如果你喜欢这个作品，欢迎点亮一颗 Star。

### Merry Christmas & Happy Coding!

❄️ ✨ 🎄 ✨ ❄️

</div>
