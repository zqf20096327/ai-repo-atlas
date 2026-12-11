# aiopshwang/deepdive-skill

⭐ 3 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/aiopshwang/deepdive-skill) · 个人维护

**让 Claude Code/Codex 代理展示阅读凭证的审计技能**

一个面向 Claude Code 与 OpenAI Codex 的 Agent Skill 与插件：要求代理在回答前声明将打开哪些资料，把结论逐条绑定到来源位置，并在报告末尾输出可审计的清单；最大任务上维护 ledger 文件，由 `ledger.py` 脚本机械核对引用句子是否存在于保存的原文中。安装方式包括 Claude Code/Codex 插件命令或 git clone 后运行 Python 安装器，支持英文与韩文两版。README 明确说明脚本不证明代理理解了所读内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Depth check：每条消息首行声明任务深度（light/deep/deepest）
- ledger.py 机械核对引用与保存原文，输出计数行与标记项
- 提供 /plugin install 与 git clone + install.py 两种安装途径
- 英文与韩文两个版本，同一流程与工具

## 适用场景

- 让编码代理汇报文档阅读的出处清单
- 核验代理报告中引用句子是否真实存在于原始资料
- 要求代理标注哪些内容是自己的推断

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7:  Claude Code plugin and skill
> L15: deepdive is an Agent Skill for Claude Code and OpenAI Codex. It pushes an AI coding agent to open the real thing in

## 星数曲线

```mermaid
xychart-beta
    title "aiopshwang/deepdive-skill 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `8747ba773a1e` · [字段定义](../../DATASET.md)*
