# AVADSA25/codec

⭐ 107 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/AVADSA25/codec) · [官网](https://opencodec.org/) · 组织维护

**将 Mac 变成纯本地语音控制 AI 工作站的命令层**

CODEC 是运行于 macOS 的语音控制命令层：Whisper 转写语音、Kokoro 合成语音、UI-TARS 视觉模型定位屏幕元素并点击，配合 92 个技能直接控制日历、邮件、浏览器等应用，多数技能绕过 LLM 直接执行。它同时是 MCP 客户端与服务端，可将 Mac 暴露给 Claude/Cursor 等客户端驱动。含对话聊天、12 个定时 agent crews、浏览器 IDE、实时语音通话与带 HMAC 签名的审计日志。MIT 许可，无云端依赖，模型可选本地或云。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音+视觉鼠标控制：截图后由 UI-TARS 返回像素坐标并点击
- MCP 双向角色：既是客户端也是服务端，两个 CODEC 可对等互联
- 12 个可定时的自主 agent crews 与人工审批的技能落盘流程
- 本地 Whisper 转写、Kokoro 语音、支持本地或云端 LLM

## 适用场景

- 全语音操作 Mac 应用与 Google Workspace
- 定时让 agent 生成研究报告并写入 Google Docs
- 把本地屏幕与技能通过 MCP 提供给 Claude/Cursor 使用

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9:  CODEC turns a Mac into a voice-controlled AI workstation that runs 100% on your machine.
> L30: **Sovereign AI Workstation** turns a Mac into a voice-controlled AI workstation that you fully own. Give it a brain
> L43: - **Cursor and Claude Desktop talk to LLMs. CODEC turns your Mac into a tool the LLM can use** — over MCP. Claude (

## 星数曲线

```mermaid
xychart-beta
    title "AVADSA25/codec 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 106 --> 108
    line [107, 107]
```

2026-11-20 107 → 2026-12-19 107（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `3348ad8dda92` · [字段定义](../../DATASET.md)*
