# victoralcazardev/skills

⭐ 17 · Shell · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/victoralcazardev/skills) · [官网](https://victoralcazar.com) · 个人维护

**为 AI 编码 agent 提供证据优先工作流的技能包**

一个面向 AI 编码 agent 的技能集合，包含 14 个 SKILL.md 格式技能，分 5 个模块：并行代码/网络调研、Orchestrator v2 波次规划、受 bwrap 沙箱约束的多模型评审面板、生产就绪审计与知识沉淀、会话收尾与检查点。技能逻辑与个人配置分离（~/.config/skills/），声明式控制模型自动/手动调用以避免上下文膨胀。支持多种 harness，提供 npm、Claude 插件市场与 git clone 三种安装方式；会话类技能标注为 Linux/实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 14 个技能分 5 模块：调研、规划、多模型评审、质量与知识、会话生命周期
- 多模型评审脚本在 Linux bwrap 沙箱内执行，缺失时以 exit 2 拒绝运行
- SKILL.md 与 openai.yaml 调用策略同步检查（tests/check-skills.sh）
- 支持 Claude Code、Codex、Antigravity、OpenCode、Cursor 等多种 harness

## 适用场景

- 让编码 agent 并行探索代码库并给出 path:line 证据
- 对高风险决策做多模型盲评面板
- 按波次并行生成和审计实施计划
- 发布前做生产就绪审计与会话安全收尾

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Harness-agnostic, evidence-first workflows for AI coding agents.**
> L18: - **Works everywhere:** flat `skills/<name>/SKILL.md` layout + synced `agents/openai.yaml` policies for Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "victoralcazardev/skills 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-10 17 → 2026-12-12 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `0fbf0dc77f02` · [字段定义](../../DATASET.md)*
