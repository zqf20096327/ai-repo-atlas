# darkroomengineering/engine

⭐ 59 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/darkroomengineering/engine) · 组织维护

**给 Claude Code/Codex 等编码工具统一配置工程规范与工作流的安装器**

为 Claude Code、Codex CLI、Google Antigravity 安装统一的 agents、skills、hooks 与 settings：默认提供与栈无关的 Core 层，可选 --darkroom 启用工作室层。通过自然语言描述触发 27 个技能（explore/fix/build/review/proof-of-work/land/handoff 等），大任务拆分给后台专用 agent，发布前需通过真实构建与测试的证明门。支持 npx/npm、curl 脚本与 PowerShell 三种安装方式，Node 18+ 或无 Node 环境均可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 27 个技能覆盖探索、修复、构建、审查、验证、合并全流程
- 向 explore/implement/test/review/security 等后台 agent 自动拆分任务
- proof gate：发布前必须证明真实构建与测试通过
- 支持 Claude Code/Codex/Antigravity 三目标，--target 可选

## 适用场景

- 团队为多名成员的编码 agent 统一安装工程规范与工作流
- 用 read-only 审查与 proof-of-work 门控 agent 的改动
- 跨会话保存/恢复任务状态（handoff）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Engine gives Claude Code, Codex, and Google Antigravity shared engineering
> L33: npx darkroom-settings
> L108: You do not need to memorize commands. Describe the outcome in plain language and Engine picks

## 星数曲线

```mermaid
xychart-beta
    title "darkroomengineering/engine 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-17", "2026-12-18", "2026-12-26", "2027-01-02"]
    y-axis "stars" 56 --> 60
    line [58, 57, 58, 59, 59]
```

2026-12-13 58 → 2027-01-02 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3f72720b69ec` · [字段定义](../../DATASET.md)*
