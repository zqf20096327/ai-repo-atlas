# devalexsantos/claudin

⭐ 3 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/devalexsantos/claudin) · 个人维护

**面向 Claude Code 用户的本地 token 用量分析与节省建议报告插件**

以 Claude Code 插件形式安装，读取本地 `~/.claude/` 下的历史与设置，用程序统计 token 用量、使用节奏与安全信号（暴露的 key、无确认模式等），生成本地 HTML 报告并给出按节省比例排序的改进行动。全部计算在本机完成，零网络调用；AI 洞察默认需用户逐次确认，由用户自己的 Claude 读取脱敏摘录生成，AI 不产出任何数字。支持中英葡之外的两个语言（英语与巴西葡语）、命令行操作与行动效果追踪。要求 Claude Code 2.1.326 以上。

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

- 程序统计 token 用量与按节省比例排序的行动建议，AI 不产出数字
- 零网络调用，仅写 `~/.claudin/`，AI 洞察需用户逐次确认且脱敏
- 安全页报告无确认模式、宽松规则与疑似 key（不显示值）
- `/claudin done` 追踪行动执行前后的用量变化

## 适用场景

- 套餐限额临近时查明 token 消耗去向并按建议缩短长对话
- 定期检查 Claude Code 会话中的安全设置与暴露的密钥
- 对比不同月份的用量并核实节省行动是否生效

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L22: ClaudIn reads that history on your computer and gives it back in plain words, for people who have never seen code: 
> L26:  How ClaudIn works. Your history in, a report out, nothing goes through us. You type /claudin; ClaudIn, on your com
> L88: 1. **It reads.** Claude Code's history and settings under `~/.claude/`, on your computer. It never changes them.
> L89: 2. **A program counts.** Tokens, share of usage, share of your plan's limit, conversations, risky settings. **No nu

## 星数曲线

```mermaid
xychart-beta
    title "devalexsantos/claudin 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3dcb77d164b6` · [字段定义](../../DATASET.md)*
