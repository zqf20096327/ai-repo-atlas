# AVADSA25/codec

⭐ 107 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/AVADSA25/codec) · [官网](https://opencodec.org/) · 组织维护

**把 Mac 变成全本地语音控制 AI 工作站的命令层**

CODEC 是运行于 macOS 的开源（MIT）语音控制 AI 工作站引擎，100% 本地运行、无云端依赖。包含 7 个子系统：语音命令层（93 个技能、视觉模型 UI-TARS 定位屏幕元素并点击）、按住说话的听写输入、右键 8 项 AI 文本服务、250K 上下文聊天与 12 个自主 agent 工作流、浏览器 IDE、实时语音通话、以及可远程访问的仪表盘与 HMAC 签名审计日志。可作为 MCP 客户端与服务器接入 Claude、Cursor、VS Code。多 agent 运行时约 800 行、零外部框架依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音+视觉控制：Whisper 转写、UI-TARS 视觉模型返回像素坐标并移动鼠标点击
- 同时充当 MCP 客户端与服务器，可被 Claude/Cursor/VS Code 驱动
- 12 个自主 agent 工作流（深度研究、竞品分析、日程简报等）可定时执行
- 93 个技能大多绕过 LLM 直接执行，含审计日志与人工审批的技能写入流程

## 适用场景

- 通过语音操控 Mac 上的应用、浏览器和 IDE
- 用本地模型做听写输入和全文翻译校对
- 定时运行多步骤 agent 工作流生成报告写入 Google Docs
- 把 Mac 暴露为 MCP 服务器供其他 AI 客户端调用屏幕与技能

## 场景标签

`语音 Agent` `GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9:  CODEC turns a Mac into a voice-controlled AI workstation that runs 100% on your machine.
> L30: **Sovereign AI Workstation** turns a Mac into a voice-controlled AI workstation that you fully own. Give it a brain

## 星数曲线

```mermaid
xychart-beta
    title "AVADSA25/codec 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 106 --> 108
    line [107, 107]
```

2026-11-21 107 → 2026-12-20 107（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 low · 依据 README sha `dba1a5f86800` · [字段定义](../../DATASET.md)*
