# sleeplesshan/dual-brain

⭐ 164 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/sleeplesshan/dual-brain) · 个人维护

**可移植 AI 技能：做设计评审、实现验证与自主改进实验**

以 agent 技能形式分发（SKILL.md + references/），加载到 Codex、Claude Code 等宿主后运行：给定目标与评估标准，agent 测量基线、提出假设、实现候选并按同一标准验证，保留最优已验证结果。内部由 Right Brain（系统级找因）、Left Brain（契约/边界/测量检查）与主 agent 协作，评审结果只读时保持 read-only。项目记忆存于 .dual-brain/MEMORY.md，分 Hot/Warm/Cold/Archived。仅聊天模式下只能给出分析或补丁建议，不能写入文件或运行测试。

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

- 目标+评估标准驱动的迭代改进循环，可设时间/试验预算
- Right/Left Brain 双评审角色与本地两轮回退机制
- 支持 Codex/Claude Code/Grok/Muse 等宿主的加载路径
- 项目记忆契约：仅存决策依据与证据，不存日志

## 适用场景

- 给 agent 一个性能目标让它迭代优化并验证
- 对模糊设计或高风险重构做双人独立评审
- 评审代码，无可证实问题时保持不变

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: Dual-Brain reviews designs, verifies implementations and runs experiments to improve a result. Right Brain looks for
> L34: |Environment|How to load Dual-Brain|
> L49: git clone https://github.com/sleeplesshan/dual-brain.git ~/.agents/skills/dual-brain

## 星数曲线

```mermaid
xychart-beta
    title "sleeplesshan/dual-brain 星数(近 11 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-30"]
    y-axis "stars" 156 --> 165
    line [157, 158, 159, 158, 159, 160, 161, 162, 163, 164, 164]
```

2026-12-01 157 → 2026-12-30 164（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3b7cea544224` · [字段定义](../../DATASET.md)*
