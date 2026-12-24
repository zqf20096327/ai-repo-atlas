# web-casa/divemakeup

⭐ 1,386 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/web-casa/divemakeup) · [官网](https://dive.makeup) · 组织维护 · 中文 README

**开源跨平台桌面视觉导师与 AI Computer Use 伴侣（Go 实现）**

100% Go 编写的跨平台桌面应用，提供实时屏幕标注、语音交互与可控的 Computer Use 代理，定位为 OpenAI Skydive 的开源替代。支持 macOS 14+/Windows 10/11/Linux（Wayland & X11），采用 BYOK 模式接入 Qwen Omni、Gemini Live、OpenAI Realtime、豆包等实时模型，本地引擎内置 llama-server 并可接 Ollama、LM Studio、Lemonade、oMLX。默认只读（M1），写操作需显式 opt-in 与审批窗口，支持 MCP 2.0 互操作、13 个签名技能包、操作审计回放与预算护栏。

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

- BYOK 接入多厂商实时模型 + 5 后端本地引擎（Ollama/LM Studio/Lemonade/oMLX）
- M1 只读默认与 S01–S32 安全矩阵，写操作独立审批窗口
- MCP 2.0（stdio + loopback HTTP/SSE）与 LIFO ActionJournal 撤销
- 13 个 Ed25519 签名的只读视觉技能包，8 种界面语言

## 适用场景

- 屏幕上实时圈注并语音指导我完成桌面操作
- 让 AI 代理以只读模式先观察再代我操作电脑
- 无 API key 时用本地模型零成本体验桌面辅导
- 通过 MCP 把桌面代理接入其他 agent 工具链

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Dive Makeup — Open-source cross-platform Skydive alternative, real-time visual desktop tutor and controllable AI Co
> L40: |**Models &amp; Pricing**|Locked to ChatGPT Pro / Business Premium|**4-Tier BYOK Model Studio + 5-Backend Local Eng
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `eed576617484` · [字段定义](../../DATASET.md)*
