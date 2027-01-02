# shashikantdev3/guessproof

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/shashikantdev3/guessproof) · [官网](https://shashikantdev3.github.io/wellasked/) · 个人维护

**让编码 agent 主动提问而非臆测的 6 个 SKILL.md 技能集**

guessproof 提供 6 个 SKILL.md 格式的 agent 技能：wellasked 将粗略需求转成可直接执行的 prompt（最多问 3 个问题并列出假设）；agent-gates 从仓库实际命令生成

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- wellasked：最多 3 问、附推荐默认值并列出假设的需求澄清技能
- prompt-check：对既有 prompt 做 review/test/port 三类任务，按严重度输出发现
- agent-gates：由脚本校验生成的规则与权限设置一致
- README 附带多次盲评运行数据并标注未测项

## 适用场景

- 让编码 agent 在执行推送/删除/迁移前先征得确认
- 把口述需求转成带检查项的可执行 prompt
- 将 prompt 移植到另一模型并复用同一测试集

## 场景标签

`提示工程` `编码 Agent` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Format: SKILL.md
> L24: Plain SKILL.md files. They work in Claude Code, Codex, GitHub Copilot, Cursor, Gemini CLI and 70+ other agents thro
> L83: |wellasked|Turns a rough request into a ready-to-run prompt, build spec or system prompt for any model. Asks at mos

## 星数曲线

```mermaid
xychart-beta
    title "shashikantdev3/guessproof 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d2f1102df49a` · [字段定义](../../DATASET.md)*
