# microsoft/apm

⭐ 4,669 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/microsoft/apm) · [官网](https://microsoft.github.io/apm/) · 组织维护

**面向 agent 供应链的依赖管理器：一个清单锁定技能/插件/MCP**

APM 将 coding agent 加载的技能、指令、提示、hooks、插件与 MCP 服务器作为依赖管理：apm.yml 声明一次，apm install 按 Claude Code、GitHub Copilot、Cursor 等 harness 各自格式写入文件，并在 apm.lock.yaml 记录 commit 与 SHA-256 哈希。支持传递依赖解析、漂移检测、隐藏 Unicode 内容扫描、hooks/MCP 审批与组织级策略文件，提供 GitHub Action 在 CI 中按 lockfile 复现安装。面向在多仓库、多机器规模化运行 coding agent 的团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- apm.yml/apm.lock.yaml 清单与锁文件机制，含 SHA-256 完整性校验与 --frozen 复现安装
- 一次声明写入多种 harness 格式（.mcp.json、.cursor/mcp.json、.codex/config.toml 等）
- apm audit 漂移检测与 CI 拉取请求检查，apm approve 审批可执行部署
- apm-policy.yml 组织策略：来源/MCP/可执行文件允许清单，warn 到 block 分阶段推行

## 适用场景

- 团队统一管理多个仓库中 agent 加载的技能、插件与 MCP 服务器
- 在 CI 中校验 agent 依赖与 lockfile 一致，防止漂移
- 企业通过内部 marketplace 与策略文件管控 agent 能力来源

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An open-source dependency manager for the agent supply chain.**
> L18: **APM treats them as dependencies.** Declare them once in `apm.yml`. `apm install` writes each one in every harness
> L87: Teams that run coding agents at scale end up building the same thing: a central team publishes approved skills, plu

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/apm 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 4443 --> 4685
    line [4463, 4467, 4480, 4490, 4496, 4512, 4523, 4524, 4526, 4536, 4546, 4550, 4559, 4561, 4564, 4575, 4582, 4603, 4616, 4621, 4626, 4638, 4645, 4650, 4653, 4665, 4665]
```

2026-11-28 4,463 → 2026-12-27 4,665（+202）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `cd3f0abe3a76` · [字段定义](../../DATASET.md)*
