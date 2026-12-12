# microsoft/apm

⭐ 4,550 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/microsoft/apm) · [官网](https://microsoft.github.io/apm/) · 组织维护

**为 coding agent 的 skills/插件/MCP 服务器提供依赖管理与治理**

APM 将 agent 加载的 skills、instructions、prompts、hooks、plugins 与 MCP 服务器当作依赖管理：apm.yml 声明、apm install 按各 harness 自有格式写入并在 apm.lock.yaml 记录 commit 与 SHA-256 哈希。支持传递依赖解析、发布包、GitHub Action CI 安装、漂移检测、隐藏 Unicode 内容扫描、hook/MCP 审批、CycloneDX/SPDX 清单导出，以及 apm-policy.yml 组织策略（warn/block 模式）。包来自 git，无账号与注册表。提供 Homebrew、curl 脚本、pip、WinGet、Scoop 等安装方式。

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

- 一份 manifest 写入多个 harness（Copilot、Claude Code、Cursor、Codex 等自有格式）
- lockfile 记录 commit 与逐文件 SHA-256，不匹配即拒绝
- apm audit 漂移检测可作为 pull request 必需检查
- 组织级 policy 文件控制允许的来源、MCP 服务器与可执行文件

## 适用场景

- 让团队各仓库的 agent 配置可复现、不再手工拷贝
- CI 中校验 agent 依赖未被篡改
- 企业统一发布经审批的 skills 与 MCP 服务器

## 场景标签

 · 领域:AI 开发工具链/agent 依赖管理

## 证据(README 行号)

> L3: **An open-source, community-driven dependency manager for the agent supply chain.**
> L18: **APM treats them as dependencies.** Declare them once in `apm.yml`. `apm install` writes each one in every harness
> L86: Teams that run coding agents at scale end up building the same thing: a central team publishes approved skills, plu

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/apm 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 4344 --> 4568
    line [4362, 4369, 4377, 4386, 4394, 4401, 4413, 4424, 4428, 4434, 4440, 4452, 4456, 4463, 4467, 4480, 4490, 4496, 4512, 4523, 4524, 4526, 4536, 4546, 4550]
```

2026-11-13 4,362 → 2026-12-12 4,550（+188）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `558acfe837c5` · [字段定义](../../DATASET.md)*
