# web-casa/divemakeup

⭐ 1,386 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/web-casa/divemakeup) · [官网](https://dive.makeup) · 组织维护 · 中文 README

**开源跨平台桌面 AI 助手：实时视觉指导与可控 computer-use**

以 100% Go 编写的跨平台桌面应用，定位为 OpenAI Skydive 的开源替代：提供实时语音、可点击穿透的屏幕圈注指导（tutor）与受控的 AI Computer Use 执行。模型接入采用 BYOK，实时层支持 Qwen Omni、Gemini Live、OpenAI Realtime、豆包与自定义 API，并内置 5 种本地引擎（llama-server、Ollama、LM Studio、Lemonade、oMLX）。默认只读（M1 Read-Only），写操作需显式批准；支持 MCP 2.0 互操作、操作审计回放与 Ed25519 签名的桌面技能包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时语音输入与点击穿透屏幕圈注指导
- 4 层角色路由（L1 决策/L2 视觉定位/L3 规划/语音）+ 5 后端本地引擎
- M1 默认只读，写操作需隔离审批窗口的显式确认
- MCP 2.0 (stdio + loopback HTTP/SSE) 与 13 个官方签名视觉技能

## 适用场景

- 让我自己带 API key 或本地模型在桌面获得实时操作指导
- 让 AI 代替我执行桌面操作，但保持只读默认和逐步审批
- 在离线沙盒里无 key 试用圈注与验证功能

## 场景标签

`GUI 自动化` `AI 助手` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open-source, cross-platform Skydive alternative — a 100% Go + MyGo Native GPU real-time visual desktop tutor &amp; 
> L34: If you like the live screen-annotation and voice-guided desktop workflow pioneered by **OpenAI Skydive**, but need 
> L42: |**Default Permissions**|High-privilege desktop automation|**M1 Read-Only by Default** (zero OS write packages link

## 星数曲线

```mermaid
xychart-beta
    title "web-casa/divemakeup 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 49 --> 1507
    line [170, 674, 987, 1167, 1295, 1335, 1386]
```

2026-12-18 170 → 2026-12-24 1,386（+1,216）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0e8320a6fd05` · [字段定义](../../DATASET.md)*
