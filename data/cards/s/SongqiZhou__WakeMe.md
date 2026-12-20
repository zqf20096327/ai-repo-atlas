# SongqiZhou/WakeMe

⭐ 7 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/SongqiZhou/WakeMe) · 个人维护 · 中文 README

**本地优先的网页监控 Agent：用自然语言描述关注点并推送结构化简报**

WakeMe 以两阶段漏斗监控网页变化：L1 结构化 diff 门在本地过滤样板与时间戳噪声（0 token），仅真实变化进入 L2 LLM Judge，按用户意图输出含 Urgency/Summary/Evidence 的简报。数据源覆盖 HTML、GitHub Releases、Hacker News、Reddit、X、RSS 与本地文件；通知通道包括桌面弹窗、ntfy、飞书、钉钉、Slack 等。无 API key 时可用离线启发式 Judge 运行；提供 Radar Web UI 与 stdio MCP Server。安装需 Python 3.10+，pip 源码安装。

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

- L1 结构化 diff 门：未变化页面 0 token，约 95% 噪声被过滤
- 14 个 API preset + 10 个本地 AI CLI（Claude Code/Codex/Qwen Code/Kimi 等）自动检测
- 支持 MCP Server，Claude Code/Cursor/OpenClaw 可部署 watch 与读取简报
- 推送通道覆盖飞书/钉钉/Telegram/Slack/Discord/ntfy/Bark/webhook 等

## 适用场景

- 盯竞品定价页，降价或新套餐时推送通知
- 跟踪 GitHub 仓库的重大版本与安全修复
- 监控 Hacker News 高分 AI 项目发布
-  careers 页面新增工程岗位时提醒求职者

## 场景标签

`浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L21: - **Intent-aware intelligence**: Only genuine changes reach the L2 LLM Judge, which evaluates the diff against your
> L33: |**L2 Intelligence Judge**|OpenAI / Claude / DeepSeek / Ollama (BYOK) or Offline Heuristic evaluates diff vs. your 
> L65: 1. **🧠 Brain** — auto-detects the **zero-API-key local AI CLIs** you're already logged in to (Claude Code, Codex, G

## 星数曲线

```mermaid
xychart-beta
    title "SongqiZhou/WakeMe 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-20"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-13 7 → 2026-12-20 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `5acba246f2ae` · [字段定义](../../DATASET.md)*
