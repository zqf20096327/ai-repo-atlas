# bjkim95/harness-your-brain

⭐ 4 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/bjkim95/harness-your-brain) · 个人维护

**给科研人员的编码 agent 插件：留存预测与盲点，保住判断力**

面向研究者的编码 agent 插件（hyb），安装于 Claude Code/Codex/Antigravity 中。机制：把工作交给 agent 前写一行预期（p:/o:），读完结果后写一行未检验项（u:），插件逐字保存并要求 agent 以 receipt（结论、证据路径、代你决定项、未检查项）形式汇报，hyb report 并排展示预测与结论；另含 m:/s:/c: 行型、14 天 revisit 提醒、每日提醒。数据存本地 .hyb/ 目录，无网络调用；需 PATH 上有 python3（测试于 3.10）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- p:/o:/u:/m:/s:/c: 六种行型在 agent 运行前后留存用户原话
- 要求 agent 以 receipt 汇报结论、可打开的证据路径、代你决定项与未检查项
- 全部数据存本地 .hyb/ 目录，不发起网络调用
- 支持韩/中/日长行形式与 hyb tutorial --sandbox 沙盒练习

## 适用场景

- 把实验对比或分析交给 agent 前先写下预期结果
- 核验 agent 汇报里哪些是它替你决定的、哪些没检查
- 写论文前用 hyb promote 找回当初记录的结论局限

## 场景标签

`编码 Agent` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L14: hyb is a small plugin for coding agents (Claude Code, Codex, Antigravity), made for researchers. Before the agent r
> L86: Restart Claude Code, open your project, and type `hyb init` in the chat. `hyb init --lang ko` (or `zh`, `ja`) puts 

## 星数曲线

```mermaid
xychart-beta
    title "bjkim95/harness-your-brain 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-11"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-11 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `ffeff5c52ecb` · [字段定义](../../DATASET.md)*
