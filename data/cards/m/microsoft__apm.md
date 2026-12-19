# microsoft/apm

⭐ 4,616 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/microsoft/apm) · [官网](https://microsoft.github.io/apm/) · 组织维护

**Agent 供应链的依赖管理器：统一声明、锁定与治理 skills/MCP**

APM 把 coding agent 加载的 skills、prompts、plugins、MCP servers 等当作依赖来管理：apm.yml 一份清单声明，apm install 按各 harness（Claude Code、Copilot、Cursor、Codex 等）各自的格式写入文件，apm.lock.yaml 记录 commit 与 SHA-256 哈希以实现可复现安装与漂移检测；另提供 Unicode 隐藏字符扫描、hooks/MCP 审批、CycloneDX/SPDX 清单导出与组织级 apm-policy.yml 治理。包来自 git，无注册中心。面向在多仓库、多 agent 工具上规模化协作的团队。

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

- 一份 apm.yml 声明，写入 9 个 harness 各自格式
- apm.lock.yaml 锁定 commit 与 SHA-256 哈希，支持 --frozen 与 apm audit --ci
- 组织级 apm-policy.yml 源/服务器/可执行审批，warn→block 模式
- 依赖解析含传递依赖，包源为 git（GitHub/GitLab/Azure DevOps）

## 适用场景

- 团队统一管理各仓库的 agent skills 与 MCP 配置
- 在 CI 中锁定并审计 agent 依赖，防供应链篡改
- 企业中央团队通过 marketplace 发布经审批的插件包

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An open-source, community-driven dependency manager for the agent supply chain.**
> L18: **APM treats them as dependencies.** Declare them once in `apm.yml`. `apm install` writes each one in every harness
> L64: - **One manifest, every harness you target** -- declared once, written for Copilot, Claude Code, Grok Build, Cursor

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/apm 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 4393 --> 4636
    line [4413, 4424, 4428, 4434, 4440, 4452, 4456, 4463, 4467, 4480, 4490, 4496, 4512, 4523, 4524, 4526, 4536, 4546, 4550, 4559, 4561, 4564, 4575, 4582, 4603, 4616]
```

2026-11-20 4,413 → 2026-12-19 4,616（+203）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `a5ef66d26c2b` · [字段定义](../../DATASET.md)*
