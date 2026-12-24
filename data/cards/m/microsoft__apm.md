# microsoft/apm

⭐ 4,650 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/microsoft/apm) · [官网](https://microsoft.github.io/apm/) · 组织维护

**为 coding agent 依赖（skills/插件/MCP）提供清单与锁file 的包管理器**

面向团队的 agent 供应链依赖管理 CLI：用 apm.yml 声明 skills、prompts、agents、hooks、插件与 MCP 服务器，apm install 将其写入各 harness（Claude Code、GitHub Copilot、Cursor、Codex 等）各自的配置格式，并记录 commit 与 SHA-256 哈希到 apm.lock.yaml。提供传递依赖解析、漂移检测、隐藏 Unicode 内容扫描、hooks/MCP 审批机制，以及 org 级 apm-policy.yml 策略（warn/block 模式）与 CycloneDX/SPDX 清单导出。包来源为 git 仓库，无需注册中心。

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

- 一份清单写入多种 harness 各自格式，lockfile 固定 commit 与 SHA-256
- 传递依赖解析与发布版本化包（#v1.2.0 锁定）
- apm audit 提供漂移检测与 CI 拉取请求检查
- org 级策略文件控制允许的来源、MCP 服务器与可执行文件

## 适用场景

- 团队统一管理各仓库的 agent skills 与 MCP 配置
- 在 CI 中校验 agent 依赖未被篡改
- 企业集中发布经过审批的 skills 与插件市场

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An open-source dependency manager for the agent supply chain.**
> L18: **APM treats them as dependencies.** Declare them once in `apm.yml`. `apm install` writes each one in every harness
> L64: - **One manifest, every harness you target** -- declared once, written for Copilot, Claude Code, Grok Build, Cursor

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/apm 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4419 --> 4671
    line [4440, 4452, 4456, 4463, 4467, 4480, 4490, 4496, 4512, 4523, 4524, 4526, 4536, 4546, 4550, 4559, 4561, 4564, 4575, 4582, 4603, 4616, 4621, 4626, 4638, 4645, 4650]
```

2026-11-25 4,440 → 2026-12-24 4,650（+210）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `624086ecf044` · [字段定义](../../DATASET.md)*
