# spencermarx/open-code-review

⭐ 407 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/spencermarx/open-code-review) · 个人维护

**面向 AI 辅助开发的多智能体代码评审 CLI 与仪表盘**

以 npm CLI 分发的代码评审编排工具：由 Tech Lead agent 按 8 阶段流程调度多个评审 agent 独立审查 git diff，随后进入结构化辩论（AGREE/CHALLENGE/CONNECT/SURFACE），最终合成去重排序的评审报告。内置 28 个评审 persona（含 Martin Fowler、Kent Beck 等命名角色），支持自定义与临时评审者。依赖已安装的 AI 编码助手（Claude Code 或 OpenCode），评审结果通过浏览器仪表盘管理，可发布到 GitHub PR。支持多轮评审与基于 spec 的需求核对。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 冗余评审 + 辩论式合成（8 阶段工作流）
- 28 个内置评审 persona，支持持久/临时自定义角色
- 基于 node:sqlite 的仪表盘：运行评审、分诊、发布 GitHub PR
- 每个评审者可配置不同模型（多模型团队）

## 适用场景

- 对大型 changeset 生成结构化导航与依赖图后再评审
- 让多个评审 agent 对照 spec 验证需求落实情况
- 将团队评审综合结果以人声风格发布到 GitHub PR
- 在反馈修复后进行第二轮迭代评审

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Customizable multi-agent code review for AI-assisted development
> L39: - **Multi-agent redundancy** — Multiple reviewer instances examine your code independently. Different attention pat
> L182: |4. Parallel Reviews|Each reviewer examines code independently based on your team config|

## 星数曲线

```mermaid
xychart-beta
    title "spencermarx/open-code-review 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-30", "2026-12-31"]
    y-axis "stars" 394 --> 408
    line [395, 397, 398, 399, 401, 402, 403, 404, 405, 407, 407]
```

2026-12-02 395 → 2026-12-31 407（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2104908e4bff` · [字段定义](../../DATASET.md)*
