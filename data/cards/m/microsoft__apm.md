# microsoft/apm

⭐ 4,564 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/microsoft/apm) · [官网](https://microsoft.github.io/apm/) · 组织维护

**给团队统一管理 agent 依赖（技能/插件/MCP）的包管理器**

APM 将编码 agent 加载的技能、指令、prompt、hooks、插件和 MCP 服务器当作依赖来管理：一个 apm.yml 清单声明，apm install 按各 harness 自有格式写入并生成含 SHA-256 哈希与 commit 锁定的 apm.lock.yaml，支持传递依赖解析与冻结安装。提供 apm audit 漂移检测、隐藏 Unicode 内容扫描、hooks/MCP 审批机制与 org 策略文件，可接入 CI 作为 PR 检查。面向在多个代码仓库和多种 agent 工具上规模化运行编码 agent 的团队。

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

- 一份 apm.yml 清单写入多种 harness 各自格式（Copilot/Claude Code/Codex/Cursor 等）
- lockfile 记录 commit 与逐文件 SHA-256 哈希，支持 --frozen 复现安装与 drift 检测
- org 策略文件管控允许的来源、MCP 服务器与可执行文件，可设为 warn/block 模式
- 支持 CycloneDX/SPDX 格式清单导出与 GitHub Action CI 集成

## 适用场景

- 让团队所有仓库用同一份清单与锁文件复现 agent 配置
- 从 Claude Code marketplace 等渠道按名安装并锁定插件
- 用组织级策略与 PR 检查管控哪些技能/MCP 服务器可被安装
- 在 CI 中检测 agent 依赖与 lockfile 的漂移

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An open-source, community-driven dependency manager for the agent supply chain.**
> L18: **APM treats them as dependencies.** Declare them once in `apm.yml`. `apm install` writes each one in every harness
> L86: Teams that run coding agents at scale end up building the same thing: a central team publishes approved skills, plu

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/apm 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 4359 --> 4579
    line [4377, 4386, 4394, 4401, 4413, 4424, 4428, 4434, 4440, 4452, 4456, 4463, 4467, 4480, 4490, 4496, 4512, 4523, 4524, 4526, 4536, 4546, 4550, 4559, 4561]
```

2026-11-15 4,377 → 2026-12-14 4,561（+184）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `2723ffa8d876` · [字段定义](../../DATASET.md)*
