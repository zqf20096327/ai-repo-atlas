# KerberosClaw/kc_ai_skills

⭐ 81 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/KerberosClaw/kc_ai_skills) · 个人维护 · 中文 README

**中文優先的 Claude Code/Codex agent skills 實用合集**

以 SKILL.md + scripts 約定組織的 agent 技能資料庫，收錄 26 個本體技能，另拆出 doc-qa 與 owl 兩個插件包，可透過 /plugin marketplace 一步安裝。技能覆蓋工作流路由、PRD 撰寫與 Azure DevOps 工作項拆分、文件對齊、Markdown 轉 PDF/PPTX、雙語圖像生成提示、角色 LoRA 訓練流程、台灣繁體中文潤稿、程式碼審查閘門與除錯紀律等；概念框架無關，可搭配任何支援 skill/prompt 載入的 LLM 客戶端，雲端或本地均可。以 MIT 授權發布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 26 個技能按工作流分組，附 workflow-router 入口與完整技能地圖
- 插件化打包：技能與所需 MCP 伺服器一步安裝於 Claude Code 與 Codex
- 覆蓋規格→實作→審查→文件→發布的軟體交付流程
- 繁體中文優先的技能內容與潤稿、簡報產出技能

## 适用场景

- 在 Claude Code 中用結構化流程寫 PRD 並拆分工作項
- 把 Markdown 報告批次轉成 PDF/PPTX 簡報
- 推送前掃描倉庫中的外洩 API key
- 為原創角色訓練跨場景一致的 LoRA

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: A collection of AI agent skills that solve real problems — not "summarize this PDF" kind of skills, but "scan my rep
> L9: > Skills follow the Claude Code skill convention (SKILL.md + scripts/), but the concepts are framework-agnostic. Thi
> L28: **Start here:** Workflow diagrams, document roles, and the complete skill map. One maintained guide covers the 26 s

## 星数曲线

```mermaid
xychart-beta
    title "KerberosClaw/kc_ai_skills 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-16", "2026-12-05", "2026-12-09"]
    y-axis "stars" 78 --> 82
    line [79, 80, 81, 81]
```

2026-11-10 79 → 2026-12-09 81（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `64b1bbcfffe9` · [字段定义](../../DATASET.md)*
