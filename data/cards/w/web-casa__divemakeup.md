# web-casa/divemakeup

⭐ 987 · Go · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/web-casa/divemakeup) · [官网](https://dive.makeup) · 个人维护 · 中文 README

**开源跨平台桌面实时视觉指导与 Computer Use 伴随工具，BYOK 接入自有模型**

以 100% Go 编写的跨平台桌面应用，提供实时屏幕圈注（click-through annotation）、语音交互与可控制的 AI Computer Use 能力，定位为 OpenAI Skydive 的开源替代，覆盖 macOS 14+/Windows 10/11/Linux（Wayland & X11）。模型接入采用 4 层角色路由（Primary 实时、L1 决策、L2 视觉定位、L3 规划）与 BYOK 配置，支持 5 种本地引擎后端；默认只读权限（M1），写操作需经隔离审批窗口显式授权；桌面技能目录带 Ed25519 离线签名与 SKILL.md 兼容，并提供 MCP 2.0 接口与 ActionJournal 撤销机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时屏幕圈注与语音指导的桌面 tutor，默认只读（M1），写操作需隔离审批窗口
- 4 层角色路由模型配置（Primary/L1/L2/L3）+ 5 种本地引擎（内置 llama-server/Ollama/LM Studio/Lemonade/oMLX）
- 13 个官方签名的只读桌面技能包，Ed25519 离线签名与 SKILL.md 兼容
- MCP 2.0 接口（stdio + loopback HTTP/SSE）、ActionJournal 撤销与 S01–S32 安全矩阵

## 适用场景

- 在桌面上获得实时圈注与语音引导的操作教学
- 用自己的 API key 或本地模型驱动桌面 agent 任务
- 在无 Electron 依赖的轻量原生应用中运行 Computer Use 工作流
- 通过 MCP 让外部 agent 程序接入桌面观察与操作能力

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Dive Makeup — Open-source cross-platform Skydive alternative, real-time visual desktop tutor and controllable AI Co
> L27: If you like the live screen-annotation and voice-guided desktop workflow pioneered by **OpenAI Skydive**, but need 
> L33: |**Models &amp; Pricing**|Locked to ChatGPT Pro / Business Premium|**4-Tier BYOK Model Studio + 5-Backend Local Eng

## 星数曲线

```mermaid
xychart-beta
    title "web-casa/divemakeup 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 89 --> 1068
    line [170, 674, 987]
```

2026-12-18 170 → 2026-12-20 987（+817）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `9400eff9b798` · [字段定义](../../DATASET.md)*
