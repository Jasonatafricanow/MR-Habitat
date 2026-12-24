# MR Habitat

[![CI](https://github.com/Jasonatafricanow/MR-Habitat/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Jasonatafricanow/MR-Habitat/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Three.js](https://img.shields.io/badge/Three.js-React%20Three%20Fiber-000000?logo=threedotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/node-%E2%89%A522.12-339933?logo=node.js&logoColor=white)
![Status](https://img.shields.io/badge/status-prototype%2C%20mock%20data-orange)

[English](README.md) | [简体中文](README.zh-CN.md) · [llms.txt](llms.txt)

**一个让长期运行的 AI Agent “被看见”的暖木色 3D 小屋：把看不见的运行状态投影为在场、走动、灯光与气泡，而不是冰冷的日志墙和监控面板。**

<p align="center">
  <img src="docs/images/habitat-demo.gif" width="880" alt="MR Habitat 实机演示：午后暖木小屋、点击桌上的事卡片、外部事件语义气泡、夜晚灯火模式与 3D 环绕镜头">
</p>
<p align="center"><sub>本地实机录屏（<code>npm run dev</code>）：午后日光、点击“桌上的事”只读卡片、触发外部模拟事件气泡、切换“灯火可亲”夜灯模式与平滑环绕视角（模拟事件驱动）。</sub></p>

---

## 为什么做 MR Habitat

> *当长期运行的 Agent 的内部状态不再只用文字日志和状态面板呈现，而是一个安静、持续、可观察的小空间时，它应该给人什么样的感觉？*

| 传统 Agent 可观测性的痛点 | MR Habitat 的设计解法 |
| :--- | :--- |
| **满屏 JSON 日志与表格毫无“在场感”** | **空间化状态投影**：在等距 3D 暖木小屋里观察 Mori 走动、窗边停留、桌前工作、沙发阅读与休息。 |
| **前端可视化层悄悄变成第二套大脑** | **纯只读投影，零认知权威**：认知始终归 [Mind Runtime](https://github.com/Jasonatafricanow/Mind-Runtime)；小屋无聊天框、无凭据、无写入通道，删掉小屋不会删掉任何真实记忆。 |
| **视觉暂停或切标签导致事件状态错乱** | **实时 TTL 语义事件**：外部事件（工作 / 新想法 / 阅读 / 休息）持续 35 秒、气泡持续 8.5 秒；即使暂停视觉动作或隐藏标签页，事件 TTL 仍按真实时间过期。 |
| **魔改游戏引擎导致沉重且难维护** | **标准 Web 栈 + 可替换资产接口**：基于 React 19、Three.js / R3F / Drei 与 `three-pathfinding`，世界与角色资产均通过独立接口解耦。 |

---

## 30 秒快速体验

```bash
npm ci
npm run dev       # http://127.0.0.1:5173（仅监听本机，零 API Key）
```

打开浏览器即可交互：
- **拖动**环绕镜头、**滚轮**缩放、切换**午后 / 夜晚**灯光、或暂停角色日常动作。
- 点击**桌面**、**书架**、**日记**查看只读示例卡片（`Esc` 关闭）。
- 点击右下角 **`···`** 打开外部事件面板，触发工作 / 新想法 / 阅读 / 休息语义气泡。
- 点击左上角**“纸木小屋”**切换两套配色方案、角色外观与减少循环动作模式。

---

## 验证与坦诚边界

需要 Node.js 22.12+：

```bash
npm test          # 运动、寻路与语义事件 TTL 单测
npm run build     # 生产构建检查
npm run preview
```

**当前原型边界**：
- 当前仅交付一套房型（两套配色方案）、原创低多边形木偶原型与固定示例卡片（无事件时的 28 秒日常节律仅为视觉表现，不是认知证据）。
- 尚未实现：通用 GLB 导入、自动骨骼重定向、世界编辑器、多人系统、真实 Mind Runtime 生产直连与真机长跑性能验证。

---

## 延伸文档（英文）

- [ARCHITECTURE.md](ARCHITECTURE.md) — 一页版模块地图、适配层边界与已踩坑点
- [docs/DESIGN.md](docs/DESIGN.md) — 设计理念与技术选型
- [docs/ASSETS.md](docs/ASSETS.md) — 世界 / 角色资产替换接口与限制
- [docs/PLAN.md](docs/PLAN.md) · [docs/VERIFICATION.md](docs/VERIFICATION.md) · [docs/product-experiment.md](docs/product-experiment.md)

React 19 · TypeScript · Vite · Three.js · React Three Fiber · Drei · `three-pathfinding` · MIT 许可（[LICENSE](LICENSE)）
