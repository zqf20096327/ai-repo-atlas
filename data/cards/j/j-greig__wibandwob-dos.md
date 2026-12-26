# j-greig/wibandwob-dos

⭐ 11 · TypeScript · 推送 2026-10-04 · [GitHub](https://github.com/j-greig/wibandwob-dos) · [官网](https://wibandwob.com) · 个人维护

**终端内桌面 shell：人类与 AI 代理共享同一窗口环境**

运行在终端里的桌面 shell，基于 TypeScript 与 blessed、以 Bun 为运行时，提供窗口管理器、菜单栏、可拖动重叠窗口、7 套主题和 22+ 个微应用（鼓机、地形生成、蚁群模拟、代码编辑器等）。AI 代理 Wib & Wob 以双声部形式嵌入 TUI，通过 HTTP 控制 API（默认 8099 端口）与 MCP 工具操作窗口、文件、浏览器与 shell。要求 Bun ≥1.0 与支持 256 色/鼠标的终端；Chrome、chafa、figlet 为可选组件。微应用为扩展模型，提供脚手架脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端内窗口管理器：重叠可拖动窗口、菜单栏、7 套可热切换主题
- AI 代理通过控制 API 与 MCP 工具操作窗口/文件/浏览器/shell
- 22+ 自包含微应用，提供脚手架脚本与宿主 UI 工具包
- 屏幕内容均可经 HTTP API 控制，支持自动化与多实例编排

## 适用场景

- 在纯终端环境中获得带窗口管理的桌面体验
- 让 AI 代理与人在同一桌面空间共同操作工具
- 用脚手架脚本开发新的终端微应用

## 场景标签

 · 领域:终端工具/桌面环境

## 证据(README 行号)

> L5: A terminal-native desktop shell where humans and AI agents share the same screen.
> L17: An AI agent (Wib & Wob — a dual-voiced symbient) coinhabits the desktop as a native citizen. It can open windows, r
> L25: WibWob-DOS started as an experiment: what if an AI agent wasn't a sidebar or a chat bubble, but a full co-inhabitan

## 星数曲线

```mermaid
xychart-beta
    title "j-greig/wibandwob-dos 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-26"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-16 11 → 2026-12-26 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f3894bc882e8` · [字段定义](../../DATASET.md)*
