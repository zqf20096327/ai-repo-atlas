# syed-imadulla/hack-kit

⭐ 3 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/syed-imadulla/hack-kit) · [官网](https://syed-imadulla.github.io/hack-kit/) · 个人维护

**黑客松团队的 AI 评审工具：选题、12 陪审团审案到路演**

以 agent 技能/插件形式分发到 Claude Code、Claude 应用、ChatGPT、Google Antigravity 等聊天 AI 环境的黑客松流程工具。提供 21 个 /hack 命令，覆盖问题解读与评分、构思、假设排序、计划检查、AI 检察官/辩护人/12 陪审团投票审案（快速模式 7 人）、路演演练与 PDF 输出；所有记录存于 .hackathon/ 文件夹。每次审案消耗约 9-15 次 agent 运行，并事先询问；PDF 生成需 Python 3 与 Chrome。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 名独立 AI 陪审团投票，脚本按固定规则计票（PASS/REVISE/FAIL/INCONCLUSIVE）
- 事实标签机制：[V]已核验、[T]团队、[AI]AI 猜测、[?]未知
- 研究模式：访谈记录分离陈述/行为/观点，标记与原文不符的引用
- 21 个 /hack 命令与 4 条预设路径（新手 5 步/研究/验证/14 步完整版）

## 适用场景

- 黑客松开始前选题并让 AI 陪审团测试想法弱点
- 没有题目时通过用户访谈研究真问题
- 路演前用模拟评委演练问答
- 为创业想法或课程项目做可行性检验

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L20: So Hack Kit does what a good mentor would. It asks you the few questions that matter, writes everything down, and p
> L135: Your idea goes into a short evidence pack. An AI prosecutor argues it won't work, a defender argues it will, and t

## 星数曲线

```mermaid
xychart-beta
    title "syed-imadulla/hack-kit 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `19e05e51249a` · [字段定义](../../DATASET.md)*
