# web-casa/divemakeup

⭐ 1,431 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/web-casa/divemakeup) · [官网](https://dive.makeup) · 组织维护 · 中文 README

**跨平台开源桌面 AI Computer Use 伴生工具，语音指令操控桌面**

纯 Go 编写的跨平台桌面 AI 伴生工具，支持 macOS 14+/Windows 10-11/Linux（Wayland 与 X11），通过语音与屏幕标注让 AI 观察并执行桌面操作。采用 BYOK 模式接入多家模型与 5 种本地推理后端，内置 4 级安全模式、隔离审批进程、0-LLM 确定性撤销，并提供 13 个 Ed25519 签名的桌面技能与 MCP 2.0 接口。内存占用约 30 MB，默认只读，经 7 个隔离进程拆分架构。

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

- 纯 Go + 原生 GPU 渲染，约 30 MB 内存，无 Electron
- BYOK 多模型接入（Qwen Omni、Gemini Live、OpenAI 等）与 5 后端本地引擎
- 4 级安全模式、独立审批进程与 0-LLM LIFO 撤销
- 13 个签名桌面技能与 MCP 2.0（stdio + HTTP/SSE）

## 适用场景

- 用语音让 AI 代为执行桌面操作并逐步确认
- 以只读模式让 AI 讲解屏幕上的操作步骤
- 通过 MCP 把桌面控制能力接入其他 agent 客户端

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15:  Open-source, cross-platform visual desktop AI tutor &amp; controllable Computer Use companion — built in 100% pure
> L75: Looking for an open-source, cross-platform alternative to proprietary desktop companions like **OpenAI Skydive**?
> L81: |**Models &amp; Privacy**|**BYOK + 5-Backend Local `$0` Engine + CLI Bridges** — Qwen Omni, Gemini Live, OpenAI, MO

## 星数曲线

```mermaid
xychart-beta
    title "web-casa/divemakeup 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 44 --> 1557
    line [170, 674, 987, 1167, 1295, 1335, 1386, 1431]
```

2026-12-18 170 → 2026-12-25 1,431（+1,261）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6c1e5fff9044` · [字段定义](../../DATASET.md)*
