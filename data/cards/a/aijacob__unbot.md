# aijacob/unbot

⭐ 11 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/aijacob/unbot) · [官网](https://github.com/marketplace/actions/unbot-ai-writing-lint) · 个人维护

**为开发者检测并改写文档中 AI 痕迹文风的 Linter**

针对 README、文档、博客等文本的写作 Linter：扫描 AI 生成式写作模式（助手残留语、套话、高频词汇、标点与节奏模式、夸大表述），按 0-100 打分，55 条规则覆盖 Wikipedia 'Signs of AI writing' 中可脚本化的模式。自动修复机械性问题，其余由 agent 改写并用 verify 核对数字、姓名、引语和链接未被改动。以单文件 Python 实现，零依赖、无 API key、无网络；提供 CLI、Agent Skill、GitHub Action、AGENTS.md guard 规则四种交付形式。明确声明不是 AI 检测器或绕过检测工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 55 条规则检测 6 类 AI 写作痕迹并输出 0-100 分
- verify 命令核对改写后数字、日期、姓名、引语与链接完整性
- voice 命令测量作者本人文风并据此豁免个人写作习惯
- 单文件 Python、零依赖、无 API key、离线运行，提供 CLI/Skill/Action 四种形态

## 适用场景

- 发布前给 README 和文档做 AI 文风检查并在 CI 中设分数门槛
- 让 Claude Code 等 agent 按我的文风改写被标记的段落
- 用 GitHub Action 在 PR 中标注 AI 痕迹所在行

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L12: **A linter for writing that sounds like a bot.** unbot scans your READMEs, docs, blog posts and landing pages for t
> L21: - **An Agent Skill** for Claude Code, Codex, Cursor, Gemini CLI, Copilot, claude.ai and any Agent Skills client. It
> L175: The detector finds patterns. The skill makes the model do the part a script can't:

## 星数曲线

```mermaid
xychart-beta
    title "aijacob/unbot 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-20", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 12
    line [3, 5, 6, 7, 10, 11, 11]
```

2026-12-10 3 → 2027-01-02 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `0c9a35c9ffb2` · [字段定义](../../DATASET.md)*
