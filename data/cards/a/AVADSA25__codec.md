# AVADSA25/codec

⭐ 107 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/AVADSA25/codec) · [官网](https://opencodec.org/) · 组织维护

**把 Mac 变成纯本地语音控制 AI 工作站的命令层**

CODEC 是运行于 macOS 的开源（MIT）语音命令层，由 Whisper（语音识别）、Kokoro（TTS）、视觉模型（UI-TARS，屏幕定位点击）与可接入的本地或云端 LLM 组成。核心机制：91 个技能多数通过触发词直接执行、绕过 LLM；右键唤起 8 项 AI 服务；12 个多步 agent crew 定时产出文档；可作为 MCP 客户端与服务器，让 Claude/Cursor/VS Code 反向驱动本机。包含 7 个子产品（Core、Dictate、Instant、Chat、Vide、Voice、Overview），带审计日志（JSONL + HMAC 签名）与人工审批的技能写入流程。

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

- 语音+视觉鼠标控制：截图后由 UI-TARS 返回像素坐标完成点击
- 91 个技能中多数绕过 LLM 直接执行，按触发词优先级匹配
- 同时充当 MCP 客户端与服务器，支持两个实例间 agent 互联
- 审计日志按 16 类事件分类，JSONL 存储、每行 HMAC 签名

## 适用场景

- 全程离线用语音操作 Mac 上的应用与浏览器
- 把 Claude/Cursor/VS Code 接入本机屏幕、应用与技能进行自动化
- 定时运行研究、邮件分拣、会议纪要等 agent 工作流
- 在本地转写语音并实时输入文本，替代云端听写工具

## 场景标签

`语音 Agent` `语音识别` `工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9:  CODEC turns a Mac into a voice-controlled AI workstation that runs 100% on your machine.
> L30: **Sovereign AI Workstation** turns a Mac into a voice-controlled AI workstation that you fully own. Give it a brain
> L64: 91 skills fire instantly: Google Calendar, Gmail, Drive, Docs, Sheets, Tasks, Keep, Chrome automation, web search, 

## 星数曲线

```mermaid
xychart-beta
    title "AVADSA25/codec 星数(近 6 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-28"]
    y-axis "stars" 106 --> 110
    line [109, 108, 109, 108, 107, 107]
```

2026-10-26 109 → 2026-11-28 107（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `bcfc8439bd5b` · [字段定义](../../DATASET.md)*
