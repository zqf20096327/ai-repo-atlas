# marcuspat/turbo-flow

⭐ 186 · Shell · MIT · 推送 2026-12-22 · [GitHub](https://github.com/marcuspat/turbo-flow) · [官网](https://www.turboflow.online/) · 个人维护

**为 AI 编码代理提供跨模型 fail-closed 审查门禁的开发者工具**

Turbo Flow 是一套面向 AI 编码代理的规则层工具包：包含 gate.sh 跨模型审查门禁（先运行确定性检查，再由不同模型家族的审查者返回 APPROVED/REVISE，fail-closed 且不自动合并）、constitution.md 宪法、git 版本化的 memory、worktree 隔离、加密密钥管理与 token 用量面板。v1-4 曾是 agentic 开发环境，v5 起移除编排功能仅保留审查脚本。依赖 Bash、Git 与 Python 3.8+，通过 curl 安装器或 npm 发布。作者 Marcus Patman（Adventure Wave Labs）。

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

- 跨模型审查门禁：审查者与构建者必须来自不同模型家族，自动拒绝同族审查
- 裁决钉定到具体 commit SHA，新提交后需重新过审，轮次上限默认 3
- protect.sh 将门禁裁决设为 GitHub 必需状态检查
- 本地 JSONL 日志、token 用量只读面板与 9 个后台自动化任务

## 适用场景

- AI 代理生成的代码在合并前强制通过另一模型家族的审查
- 为多仓库提供统一的门禁裁决与健康摘要
- 团队希望将代理审查规则以 git 版本化方式沉淀

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  turbo-flow — a developer tool: the live pipeline where a builder
> L43: Turbo Flow bundles no agent and no orchestrator. It names harnesses by **role**, and works with any tool that reads
> L76: |`gate.sh`|a cross-model review gate — deterministic checks first (they're free), then a reviewer from a **differen

## 星数曲线

```mermaid
xychart-beta
    title "marcuspat/turbo-flow 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-12-07", "2026-12-23"]
    y-axis "stars" 183 --> 187
    line [185, 184, 185, 186, 186]
```

2026-11-24 185 → 2026-12-23 186（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `ed8945f43438` · [字段定义](../../DATASET.md)*
