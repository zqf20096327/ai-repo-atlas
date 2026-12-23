# nocodework/ai-context-kit

⭐ 37 · Shell · MIT · 推送 2026-12-16 · [GitHub](https://github.com/nocodework/ai-context-kit) · [官网](https://nocodework.io) · 组织维护

**为个人与公司生成可复用 AI 上下文文件的模板与 Claude Code 技能包**

包含两个 Claude Code 技能（personal-context 与 company-context）和纯 Markdown 模板：技能通过问答访谈方式探查信息缺口并生成上下文文件，不使用 Claude Code 的用户可自行填写模板。产物为 personal-context.md 与 company-context.md，README 按工具分别说明粘贴/上传位置（ChatGPT Projects、Claude Projects、Gemini Skills、Cursor rules、AGENTS.md 等）。提供 "refresh my context" 更新已有文件；另有英文与波兰语示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个 Claude Code 技能以访谈方式生成上下文文件
- 不依赖 Claude Code 的纯 Markdown 模板路径
- 按 ChatGPT/Claude/Gemini/Cursor/Agent CLI 分别给出使用位置说明
- 提供 refresh 命令更新过期上下文

## 适用场景

- 为 AI 工具维护一份关于自己和公司的统一上下文
- 把公司介绍、客户画像、语气规范写入 Custom GPT/Claude Project
- 团队内统一 AI 回复的品牌口径

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: Build a reusable **context file about you and your company**, once — then drop it into any AI tool so every answer i
> L11: One context file, used across ChatGPT, Claude, Gemini, Cursor and CLAUDE.md

## 星数曲线

```mermaid
xychart-beta
    title "nocodework/ai-context-kit 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-23"]
    y-axis "stars" 35 --> 38
    line [36, 37, 37]
```

2026-11-24 36 → 2026-12-23 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a084a390b38b` · [字段定义](../../DATASET.md)*
