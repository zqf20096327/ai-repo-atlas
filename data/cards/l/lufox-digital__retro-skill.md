# lufox-digital/retro-skill

⭐ 36 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/lufox-digital/retro-skill) · [官网](https://github.com/netresearch/retro-skill) · 组织维护

**给 AI 编码 agent 做会话复盘的 /retro 技能，沉淀规则与技能更新**

以 Claude Code 插件形式分发的 /retro 会话复盘技能：读取当前 agent 会话转录，先运行 21 类确定性信号的机械预扫描以降低 token 成本，再由 LLM 作为主分类器识别摩擦、未达成目标与可复用经验，将每条候选处理为提案或处置结论。按权威优先原则路由到七个目的地（全局规则、项目规则、技能 PR、新技能、checkpoint、harness 产物、外部权威源），修改前校验既有授权，未覆盖的决策交由人工确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种模式：Sweep/Spotlight/Outcome/Audit/Promote/Done
- 21 类确定性信号的机械预扫描 + LLM 主分类的双层流水线
- 按权威优先原则路由到七个学习目的地
- 学习契约区分观察/事实/决策/偏好/假设及五个状态

## 适用场景

- 会话结束后复盘 agent 编码过程中的摩擦点
- 将可复用经验沉淀为项目规则或技能更新 PR
- 定期审计过去会话决策的实际成效
- 在本地记忆堆积后重新归位到规范所有者

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **LLM-driven session retrospection for AI coding agents: runs in Claude Code and Codex, and reads opencode sessions 
> L19: In the terms used elsewhere: `/retro` is a blameless postmortem and lessons-learned loop for agentic coding session
> L43: |Claude Code|The host that runs the plugin and the `/retro` command|

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/retro-skill 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-19"]
    y-axis "stars" 32 --> 37
    line [33, 34, 35, 36, 36]
```

2026-12-05 33 → 2026-12-19 36（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `2417b9f23a00` · [字段定义](../../DATASET.md)*
