# web-casa/divemakeup

⭐ 1,472 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/web-casa/divemakeup) · [官网](https://dive.makeup) · 组织维护 · 中文 README

**开源跨平台桌面视觉 AI 代理：语音指令操控并讲解电脑操作**

以纯 Go 编写的桌面 Computer Use 伴侣应用，约 30 MB 内存、无 Electron。用户通过实时语音下达指令，应用经截图感知桌面并执行或演示操作，默认只读，提供 4 档安全模式、独立审批进程与 0-LLM 撤销。模型采用 BYOK：支持 Qwen、Gemini Live、OpenAI 等云 API 及 5 种本地引擎（内置 llama-server、Ollama、LM Studio、Lemonade、oMLX），并通过 MCP 2.0 供外部客户端接入。支持 13 个 Ed25519 签名的可视化技能与原生回放审计。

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

- 跨平台（macOS 14+/Windows 10/11/Linux Wayland & X11）安装包，纯 Go 约 30 MB 内存
- BYOK 多模型：云端 API 与 5 后端本地引擎
- 4 模式安全控制、隔离审批进程与 0-LLM 确定性撤销
- 13 个官方签名桌面技能与 MCP 2.0（stdio + HTTP/SSE）

## 适用场景

- 用语音让 AI 代理替我操作桌面应用
- 需要本地模型离线驱动桌面自动化
- 通过 MCP 把桌面控制能力接入 Claude/Cursor 等客户端
- 希望每步操作可审计回放并随时撤销

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L15:  Open-source, cross-platform visual desktop AI tutor &amp; controllable Computer Use companion — built in 100% pure
> L75: Looking for an open-source, cross-platform alternative to proprietary desktop companions like **OpenAI Skydive**?
> L81: |**Models &amp; Privacy**|**BYOK + 5-Backend Local `$0` Engine + CLI Bridges** — Qwen Omni, Gemini Live, OpenAI, MO

## 星数曲线

```mermaid
xychart-beta
    title "web-casa/divemakeup 星数(近 9 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 40 --> 1602
    line [170, 674, 987, 1167, 1295, 1335, 1386, 1431, 1472]
```

2026-12-18 170 → 2026-12-26 1,472（+1,302）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9a56ee0da5e3` · [字段定义](../../DATASET.md)*
