# microsoft/apm

⭐ 4,603 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/microsoft/apm) · [官网](https://microsoft.github.io/apm/) · 组织维护

**为编码 Agent 的技能/插件/MCP 依赖提供清单、锁文件与策略管理**

面向 agent 供应链的依赖管理 CLI：用户在 apm.yml 中声明 skills、prompts、agents、hooks、plugins 与 MCP servers，apm install 按 Claude Code、GitHub Copilot、Cursor、Codex 等各 harness 自身的格式写入文件，并在 apm.lock.yaml 记录 commit 与 SHA-256 哈希以实现可复现安装与漂移检测；apm-policy.yml 支持组织级来源与可执行文件的审批策略。包直接来自 git，无中心 registry。提供 Homebrew、安装脚本、pip、WinGet、Scoop 等多种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一份 manifest 写入所有目标 harness 的自有格式（含各自 MCP 配置文件）
- 锁文件记录 commit 与逐文件 SHA-256，哈希不匹配即拒绝
- apm audit 可作 CI PR 检查，apm approve 审批 hooks 与 MCP servers
- 组织策略文件 apm-policy.yml 支持 warn/block 两种模式分阶段推行

## 适用场景

- 团队在多仓库间统一分发经审批的技能、插件与 MCP servers
- 保证新成员克隆仓库或 CI 环境中得到与本地一致的 agent 配置
- 在 PR 中检查 agent 依赖的漂移与来源合规

## 场景标签

 · 领域:开发者工具/依赖管理

## 证据(README 行号)

> L3: **An open-source, community-driven dependency manager for the agent supply chain.**
> L18: **APM treats them as dependencies.** Declare them once in `apm.yml`. `apm install` writes each one in every harness
> L86: Teams that run coding agents at scale end up building the same thing: a central team publishes approved skills, plu

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/apm 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 4376 --> 4600
    line [4394, 4401, 4413, 4424, 4428, 4434, 4440, 4452, 4456, 4463, 4467, 4480, 4490, 4496, 4512, 4523, 4524, 4526, 4536, 4546, 4550, 4559, 4561, 4564, 4575, 4582]
```

2026-11-18 4,394 → 2026-12-17 4,582（+188）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `d56371e44ea1` · [字段定义](../../DATASET.md)*
