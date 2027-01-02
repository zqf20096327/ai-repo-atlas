# stenolabs/stenoai

⭐ 1,408 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/stenolabs/stenoai) · [官网](https://stenoai.co/) · 组织维护

**隐私优先的本地 AI 会议记事本，面向政府与国防场景**

跨平台（macOS/Windows/Linux）桌面应用：录制会议后在设备本地完成转录与摘要，默认使用本地模型，可选接入外部云模型。核心机制包括 Parakeet 实时转录（Apple Silicon/MLX）、Sortsort/Nemotron 说话人分离、自动检测会议起止、`.stenomeeting` 导入导出包，以及通过只读 MCP 服务器向 Claude/Cursor 等工具开放笔记。转录支持 25 种实时语言、99 种停录后语言。Windows 版本标注为 alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 AI 默认处理录音、转录与摘要，外部提供商为可选项
- Parakeet TDT v3 在 Apple Silicon 上实时转录并生成即时摘要
- 只读 MCP 服务器供 Claude、Cursor、Claude Code、Codex 读取会议笔记
- 支持 OpenRouter/OpenAI/Anthropic/LiteLLM/AWS Bedrock/vLLM 等可选云端模型

## 适用场景

- 会议中实时记录并自动生成带说话人标签的转录与摘要
- 在涉密环境下离线处理会议录音
- 通过对话查询历史会议内容或跨会议汇总行动项
- 把会议笔记导出为 Markdown 同步到 Obsidian

## 场景标签

`语音识别` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L15:  StenographAI is a privacy-first AI notepad for confidential conversations. Record, summarise, and query meetings w
> L42: - **Privacy-first**: local AI processes your recordings, transcripts, and summaries on your device. External AI pro
> L43: - **Live speaker labels** — Real-time on-screen text as you speak via Parakeet TDT v3 on Apple Silicon (MLX). Grano

## 星数曲线

```mermaid
xychart-beta
    title "stenolabs/stenoai 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-24", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1398 --> 1410
    line [1399, 1400, 1404, 1405, 1406, 1405, 1406, 1409, 1408, 1408]
```

2026-12-04 1,399 → 2027-01-02 1,408（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e6462a25fdd6` · [字段定义](../../DATASET.md)*
