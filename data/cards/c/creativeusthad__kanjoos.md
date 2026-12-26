# creativeusthad/kanjoos

⭐ 7 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/creativeusthad/kanjoos) · 个人维护

**降低 AI agent token 消耗的技能：让用量与积分更耐用**

以 Agent Skills 标准分发的技能包，安装后指导 Claude、Codex、Gemini CLI、Cursor 等 agent 减少读取与输出：读前先 grep、按行范围读文件、用 outline 脚本把大日志压缩为要点、diff 代替整文件、少而大的操作步骤。杂活（批量摘要、打标、抽取）经 ask 脚本按序回退到 Ollama、OpenRouter 免费模型、Gemini 或 Groq。自身零依赖，Python 3.8+ 运行辅助脚本。作者声明基准仅 4 个任务各跑一次，短任务可能反而更耗 token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从读、说、做三方面压缩上下文：outline 将 3 MB 日志压缩为约 250 token 要点
- ask 脚本按 Ollama→OpenRouter :free→Gemini→Groq 顺序回退执行杂活
- 支持 Claude Code 插件、npx skills CLI、shell 脚本批量安装到本机全部 agent 目录
- 提供 handoff 短摘要与 audit 每回合加载项盘点等指令

## 适用场景

- 长时间编码会话中延长 Claude/Codex 的用量额度
- 用本地 Ollama 处理含隐私数据的批量摘要与抽取
- 把大日志喂给 agent 前先压缩 token 占用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: **kanjoos** (Hindi/Urdu for *miser*) is an agent skill that makes Claude, Claude Code, Codex, Gemini CLI, Cursor, Co
> L17: |**Free models do the grunt work**|Bulk summarizing, tagging and extraction go to **local Ollama, OpenRouter free m

## 星数曲线

```mermaid
xychart-beta
    title "creativeusthad/kanjoos 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-26"]
    y-axis "stars" 5 --> 8
    line [6, 7, 7]
```

2026-12-20 6 → 2026-12-26 7（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `aca16d7905c6` · [字段定义](../../DATASET.md)*
