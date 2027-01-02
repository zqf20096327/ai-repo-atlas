# rlaope/ultraprompt

⭐ 42 · Python · MIT · 推送 2026-10-28 · [GitHub](https://github.com/rlaope/ultraprompt) · 个人维护

**给编码 agent 提供蒸馏自前沿模型推理轨迹的策略提示词技能集**

一套以 SKILL.md 形式发布的编码 agent 策略提示词：设计约 16 个领域的编码用例，在 Claude Code 上运行前沿模型会话，从会话轨迹（思考块、工具调用序列、自我修正）中提取反复出现的解题策略，沿正交策略轴蒸馏为 8 个核心技能与 4 个候选技能。技能采用 Agent Skills frontmatter 格式，可被 Claude Code 插件机制自动发现，也可粘贴到其他 agent 的系统提示词中使用。v0.2 阶段轨迹证据尚未落地，技能均为基线草稿。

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

- 从真实前沿模型会话轨迹中蒸馏策略，每条技能附带 CASES.md 证据日志
- 按策略轴而非领域组织技能（探索策略、假设管理、验证纪律等 8 核心 + 4 草稿）
- 提供 Claude Code 插件、一键 shell 安装脚本与无终端安装三种方式
- 技能使用标准 Agent Skills frontmatter 字段，可加载到 Codex 等其他客户端

## 适用场景

- 为编码 agent 的系统提示词注入前沿模型的解题策略
- 调试任务密集时叠加 hypothesis-management 与 self-correction-loop 技能
- 在多个 agent 客户端间复用同一套提示词技能目录

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: Portable strategy skills for coding agents, to be distilled from the reasoning traces of a frontier coding model. (v
> L7: The pipeline: run a broad set of coding cases — frontend state machines, high-traffic backends, ML training loops, k
> L76: **Claude Code plugin** — adds the marketplace and installs every skill (manifests in `.claude-plugin/` follow the p

## 星数曲线

```mermaid
xychart-beta
    title "rlaope/ultraprompt 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-16", "2026-12-22", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 36 --> 43
    line [37, 38, 39, 40, 41, 42, 42]
```

2026-12-04 37 → 2027-01-02 42（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `bc413569c4b1` · [字段定义](../../DATASET.md)*
