# AVADSA25/codec

⭐ 107 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/AVADSA25/codec) · [官网](https://opencodec.org/) · 组织维护

**macOS 本地语音控制 AI 工作站：语音操控电脑与运行 agent**

将 Mac 变成完全本地运行的语音控制 AI 工作站，由 CODEC 引擎驱动：语音唤醒与命令（Whisper 转写）、屏幕视觉点击（UI-TARS 定位坐标）、实时听写、系统级右键 AI 服务、25 万上下文对话、12 个多步骤 agent crew、浏览器 IDE，以及可从任意设备访问的仪表盘与审计日志。支持接入本地或云端 LLM，并作为 MCP 服务器与 Claude、Cursor、VS Code 等客户端互操作。限 macOS，MIT 许可，开源版无订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音+视觉点击：Whisper 转写、UI-TARS 屏幕定位、pyautogui 执行点击
- 95 个技能多数绕过 LLM 直接执行，按触发词特异性匹配
- 同时作为 MCP 客户端与服务器，可与 Claude/Cursor/VS Code 互操作
- 约 800 行零依赖多 agent 运行时与技能自写入审批流

## 适用场景

- 全程语音操控 Mac 上的应用、浏览器与 IDE
- 纯本地环境下语音听写并润色消息草稿
- 定时运行研究与报告类 agent crew 并写入 Google Docs
- 把 Mac 的屏幕、应用与技能通过 MCP 暴露给 Claude/Cursor

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9:  CODEC turns a Mac into a voice-controlled AI workstation that runs 100% on your machine.
> L30: **Sovereign AI Workstation** turns a Mac into a voice-controlled AI workstation that you fully own. Give it a brain

## 星数曲线

```mermaid
xychart-beta
    title "AVADSA25/codec 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 106 --> 108
    line [107, 107]
```

2026-12-02 107 → 2027-01-01 107（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 low · 依据 README sha `c853878b62de` · [字段定义](../../DATASET.md)*
