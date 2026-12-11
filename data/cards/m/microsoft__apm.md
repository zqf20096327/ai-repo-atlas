# microsoft/apm

⭐ 4,546 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/microsoft/apm) · [官网](https://microsoft.github.io/apm/) · 组织维护

**给团队的 agent 依赖管理器：清单+锁file+策略统一治理**

将 agent 加载的 skills、plugins、MCP servers 等视为依赖：apm.yml 一处声明，apm install 为各编码工具以其自有格式写出并记录 commit 与 SHA-256 于 apm.lock.yaml，支持传递依赖解析与 git 来源分发。三条主线：manifest 跨工具可移植、lockfile 提供哈希校验/漂移检测/隐藏 Unicode 内容扫描与 CycloneDX/SPDX 导出、org policy 支持组织级来源与可执行审批并通过 CI check 强制。面向在多仓库规模化使用编码 agent 的团队。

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

- 一份 apm.yml 声明、为 Copilot/Claude Code/Codex 等多种 harness 各自格式落盘
- apm.lock.yaml 记录 commit 与逐文件 SHA-256，--frozen 可复现安装
- apm audit 漂移检测与 CI 门禁、apm approve 审批 hooks/MCP servers
- apm-policy.yml 组织级来源/可执行策略，warn 与 block 两档

## 适用场景

- 团队统一管理各仓库的 skills 与 MCP servers 配置
- 在 CI 中校验 agent 依赖未被篡改或漂移
- 企业通过内部 marketplace 发布经审批的 agent 能力包

## 场景标签

 · 领域:AI 生态/工程治理

## 证据(README 行号)

> L3: **An open-source, community-driven dependency manager for the agent supply chain.**
> L18: **APM treats them as dependencies.** Declare them once in `apm.yml`. `apm install` writes each one in every harness
> L86: Teams that run coding agents at scale end up building the same thing: a central team publishes approved skills, plu

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/apm 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 4335 --> 4565
    line [4354, 4362, 4369, 4377, 4386, 4394, 4401, 4413, 4424, 4428, 4434, 4440, 4452, 4456, 4463, 4467, 4480, 4490, 4496, 4512, 4523, 4524, 4526, 4536, 4546, 4546]
```

2026-11-12 4,354 → 2026-12-11 4,546（+192）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `0c6866f842d5` · [字段定义](../../DATASET.md)*
