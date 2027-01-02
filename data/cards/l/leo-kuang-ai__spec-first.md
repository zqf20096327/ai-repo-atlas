# leo-kuang-ai/spec-first

⭐ 120 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/leo-kuang-ai/spec-first) · [官网](http://spec-first.cn/) · 个人维护 · 中文 README

**给 AI 编程宿主补上规格驱动、可验证交付的 CLI 工作流**

spec-first 是规格驱动开发（SDD）的 AI Coding Harness：通过 npm 全局安装的 CLI 在 Git 仓库内生成受管文件与 Skill（spec-brainstorm、spec-plan、spec-work、spec-code-review、spec-lfg、spec-compound 等），具体任务在 Claude Code、Codex 等宿主会话中执行。宿主提供模型、工具与权限，本工具补齐跨宿主可交接的规格与计划、用确定性脚本核验输入与交付边界（记录命令、退出码和日志）、把验证过的解法沉淀回 docs/solutions/。需 Node.js >=20.0.0、npm、Git 和至少一个受支持的宿主 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供从需求澄清到实现、审查、经验沉淀的 Skill 工作流（约 20 个命名 Skill）
- 用确定性脚本核验交付边界，记录命令、退出码和日志作为验证证据
- 支持 Claude Code、Codex、Kiro、Qoder 等多种宿主，规格跨宿主可交接
- CLI 提供 quickstart/doctor/init/update/clean 等受管文件维护命令

## 适用场景

- 在 AI 编程会话中先澄清需求与验收标准再动手实现
- 多人或跨会话开发时交接已验证的计划与解法
- 对照原始验收标准只读审查 AI 产出的本地变更

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: `spec-first` 是面向规格驱动开发（SDD）的 AI Coding Harness，把需求、计划、实现、审查、验证和工程知识连接起来。你可以在 Claude Code 里澄清需求，在 Codex 里继续实现，让评审者依据原
> L18: > **和直接用宿主对话有什么区别？** 宿主提供模型、工具和执行权限；`spec-first` 补上三件宿主不会替项目长期维护的事：跨宿主可交接的规格与计划、用确定性脚本核验输入与交付边界、把验证过的解法按适用条件沉淀回仓库。
> L22: 准备好 Node.js `>=20.0.0`、npm、Git 和一个支持的 AI 编程工具。下文把这些工具称为宿主。CLI 负责安装和维护，具体任务在宿主会话中执行。

## 星数曲线

```mermaid
xychart-beta
    title "leo-kuang-ai/spec-first 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-20", "2026-12-24", "2026-12-25", "2027-01-02"]
    y-axis "stars" 113 --> 121
    line [114, 115, 116, 117, 118, 119, 120, 120]
```

2026-12-04 114 → 2027-01-02 120（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5c7a80c6e53d` · [字段定义](../../DATASET.md)*
