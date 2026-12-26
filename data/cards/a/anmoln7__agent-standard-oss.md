# anmoln7/agent-standard-oss

⭐ 19 · Shell · MIT · 推送 2026-12-25 · [GitHub](https://github.com/anmoln7/agent-standard-oss) · [官网](https://anmoln7.github.io/agent-standard-oss/) · 个人维护

**让 AI 编码 agent 指令文件保持单一来源与准确的规范和工具**

agent-standard 是一套约束 AI 编码 agent 指令文件（AGENTS.md/CLAUDE.md）的小型规范，配若干无依赖 bash 脚本：AGENTS.md 作为唯一权威源、CLAUDE.md 用一行 include 指向它，辅以子目录作用域规则、修复日志（docs/solutions/）、Keep in sync 同步块和会话启动自愈钩子。另含提交身份规范、pre-commit 密钥扫描、模型路由策略与多 agent 并行规则。提供 curl 一键安装、adopt 引导向导、只读检查与 GitHub Action CI 强制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AGENTS.md 单一权威源 + CLAUDE.md 一行 include，跨 harness 无锁定
- adopt --check 输出 L0–L3 成熟度评分与机器可读 JSON（STD-01…STD-06）
- 分层自动化边界表：从纯文档到可写自动化逐级选择
- 可作 GitHub Action 在 CI 中检测指令漂移

## 适用场景

- 仓库里 AGENTS.md 与 CLAUDE.md 内容重复失步时统一管理
- 在 CI 中强制检查 AI agent 指令文件是否漂移
- 团队采用统一的多模型路由与 agent 提交规范

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L25: agent-standard is a small, opinionated convention for structuring the instruction
> L68: agent-standard is **cross-harness** — a *harness* is whichever tool runs your agent
> L83: |**Read-only checks**|`adopt --check`, `repo-audit`, the `standard-compliance` CI action|Read-only — scans and repo

## 星数曲线

```mermaid
xychart-beta
    title "anmoln7/agent-standard-oss 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-27 19 → 2026-12-26 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0d3721329dac` · [字段定义](../../DATASET.md)*
