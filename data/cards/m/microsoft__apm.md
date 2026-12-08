# microsoft/apm

⭐ 4,536 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/microsoft/apm) · [官网](https://microsoft.github.io/apm/) · 组织维护

**为 coding agent 依赖（技能/插件/MCP）提供的包管理器**

面向运行 coding agent 的团队，把 skills、prompts、plugins、MCP servers 等智能体加载内容统一为依赖：apm.yml 声明、apm.lock.yaml 以 commit 与 SHA-256 固定、apm install 为每个 harness（Copilot、Claude Code、Cursor 等）写出各自格式的文件，支持传递依赖解析、内容扫描、apm audit 漂移检测与 org policy 治理，并可导出 CycloneDX/SPDX 清单。提供 brew、curl、winget、pip 等多种安装途径。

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

- 一个 manifest 写入多个 harness 各自格式，含传递依赖解析
- lockfile 以 commit + SHA-256 固定并做完整性校验与漂移检测
- org policy 支持允许/拒绝来源与可执行文件，warn/block 模式分级
- 内容扫描拦截隐藏 Unicode 指令字符

## 适用场景

- 团队统一管理各仓库中 agent 加载的技能与 MCP 配置
- CI 中用 lockfile 复现一致的 agent 环境并做 PR 检查
- 企业自建经审批的 agent 能力 marketplace

## 场景标签

 · 领域:AI 生态/开发工具链

## 证据(README 行号)

> L3: **An open-source, community-driven dependency manager for the agent supply chain.**
> L18: **APM treats them as dependencies.** Declare them once in `apm.yml`. `apm install` writes each one in every harness

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/apm 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4075 --> 4567
    line [4116, 4293, 4337, 4354, 4362, 4369, 4377, 4386, 4394, 4401, 4413, 4424, 4428, 4434, 4440, 4452, 4456, 4463, 4467, 4480, 4490, 4496, 4512, 4523, 4524, 4526, 4526]
```

2026-11-07 4,116 → 2026-12-08 4,526（+410）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `19e6f52cca33` · [字段定义](../../DATASET.md)*
