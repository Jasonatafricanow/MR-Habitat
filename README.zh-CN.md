# MR Habitat

[![CI](https://github.com/Jasonatafricanow/MR-Habitat/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Jasonatafricanow/MR-Habitat/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Three.js](https://img.shields.io/badge/Three.js-React%20Three%20Fiber-000000?logo=threedotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/node-%E2%89%A522.12-339933?logo=node.js&logoColor=white)
![Status](https://img.shields.io/badge/status-prototype%2C%20mock%20data-orange)

[English](README.md) | [简体中文](README.zh-CN.md)

**一个让长期运行的 Agent “被看见”的 3D 小屋：它的状态不再只是日志和面板，而是呈现为在场、走动和活动。**

- **只做投影，不做权威。** Habitat 只渲染外部给它的状态；认知的来源始终是 [Mind Runtime](https://github.com/Jasonatafricanow/Mind-Runtime)，删掉一个 Habitat 不会删掉它所呈现的任何东西。
- **事件驱动，不是聊天。** 外部事件（工作、新想法、阅读、休息）以有时效的状态和气泡驱动角色；没有聊天框、没有凭据，也没有写入认知的通道。
- **用标准组件搭建。** React Three Fiber、Drei 和 three-pathfinding，配原创低多边形角色；世界和角色资产走可替换的接口。

<p align="center"><img src="docs/images/habitat-room.png" alt="MR Habitat: an isometric 3D room where the agent Mori moves between a desk, bookshelf and diary" width="860"></p>
<p align="center"><sub>本地演示，由模拟活动事件驱动（<code>npm run dev</code>）。拖动环绕、滚轮缩放、点击物件查看。</sub></p>

```bash
npm ci
npm run dev       # http://127.0.0.1:5173，仅监听本机
```

一页版架构地图（模块依赖、接口约定、已踩坑点）：[ARCHITECTURE.md](ARCHITECTURE.md)。

## 这是什么

MR Habitat 是 Mind Runtime 的一个实验性交互可视化层，是 Observation Window（OW）的空间化尝试：把原本用状态面板、日志和文字展示的 Agent 运行状态，投影成一个可以被观察和轻度交互的持续空间。它不负责思考，也不负责聊天，只负责让 Agent“被看见”。

Habitat 不打算成为另一个认知系统、记忆系统或主要的聊天界面。Telegram 等现有 Agent 客户端仍是主要的交互入口。

它关注一个问题：

> 当长期运行的 Agent 的内部状态不再只用文字和面板表示，而是一个持续、可观察的环境时，它应该给人什么样的感觉？

第一个里程碑不是做一个虚拟世界，而是验证“空间在场感”是否是 MR Observation Window 有用的延伸。设计上先轻量再丰富，不绑定特定世界和角色，先读后写，兼容外部制作的资产，并通过很窄的适配层与 Mind Runtime 松耦合。

## 第一版可以做什么

- 在暖木色的 3D 小屋里观察 Mori：走动、窗边停留、桌前工作、沙发阅读与休息。
- 拖动环绕、滚轮缩放、重置镜头；切换午后与夜晚、暂停视觉活动。
- 点击书架、桌面、日记查看只读示例信息；Escape 关闭。
- 右下角 `···` 打开外部事件演示：工作 / 新想法 / 阅读 / 休息。状态持续 35 秒，speech bubble 8.5 秒后消失。首次进入 12 秒后自动演示一次工作事件，手动操作优先。
- 左上角“小屋”按钮切换两套配色与演示角色外观、显示标记、减少循环动作。
- 无事件时以 28 秒为一段进行低强度的视觉日常。页面隐藏后暂停视觉活动，外部事件仍按真实时间过期。

暂停只冻结角色与本地日常时钟。外部事件 TTL 继续走，恢复后消费仍有效的最新状态。暂停不冻结相机操作。

## 范围与技术栈

React 19 + TypeScript + Vite；Three.js / React Three Fiber / Drei；three-pathfinding；Three AnimationMixer。没有 fork 游戏项目，没有自制 renderer 或 pathfinding engine。

Habitat 自己维护角色的空间与动画状态、镜头、临时 UI。没有聊天框、MR 凭据、生产连接、记忆存储或 cognition 写入接口。Ambient 是视觉节奏，不是认知证据。书架等信息是固定的示例快照，不是实际 MR 内容。

当前只交付一套房型；两套配色不代表两种房屋。资产替换接口已拆开，但通用 GLB 文件导入、自动骨骼重定向、世界编辑器、多人系统都未实现。当前 character 是原创的低多边形木偶原型，动作仍是风格化表现。真实 MR 集成、真实手机性能与长期运行稳定性需要后续验证。

## 验证

需要 Node.js 22.12+。

```bash
npm test
npm run build
npm run preview
```

GitHub Actions 在 push / pull request 上执行 `npm ci`、`npm test` 和 `npm run build`，作为公开的持续验证入口。

## 文档（英文）

- [短设计与选型](docs/DESIGN.md)
- [实现计划](docs/PLAN.md)
- [世界 / 角色消费接口及限制](docs/ASSETS.md)
- [验证记录](docs/VERIFICATION.md)
- [产品实验记录](docs/product-experiment.md)

## 许可

MIT，见 [LICENSE](LICENSE)。
