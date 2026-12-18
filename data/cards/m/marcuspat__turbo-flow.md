# marcuspat/turbo-flow

⭐ 186 · Shell · MIT · 推送 2026-12-16 · [GitHub](https://github.com/marcuspat/turbo-flow) · [官网](https://www.turboflow.online/) · 个人维护

**为 AI 编码 agent 提供跨模型代码评审门禁与治理脚本的工具包**

一组 Bash/Python 脚本工具包（rig-lite），本身不捆绑 agent 或编排器：先执行确定性检查，再要求来自另一模型家族的评审者返回可解析的 APPROVED/REVISE 结论，失败即关闭、永不自动合并；每次裁决写入本地 JSONL 日志并固定到被评审的 commit SHA。附带 tf 一体化命令、分支保护配置、加密密钥管理、git 版本化记忆模板与 token 用量面板。要求各 harness CLI 已登录；v1-4 版本曾包含编排环境，v5 起精简为评审脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 跨模型评审门禁：builder 与 reviewer 必须来自不同模型家族，fail-closed
- 裁决固定到被评审 SHA，新提交使 PR 重新变为未门禁状态
- tf 一体化命令：gate/test/status/tokens/digest/secrets 等子命令
- 加密密钥管理自动探测后端（Keychain/libsecret/age）

## 适用场景

- 为 AI 生成的 PR 在合并前强制跨模型评审
- 多个 agent CLI 并行工作时的 worktree 与密钥管理
- 跟踪多 harness 的 token 用量与仓库健康度

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L24: Turbo Flow bundles no agent and no orchestrator. It names harnesses by **role**, and works with any tool that reads
> L57: |`gate.sh`|a cross-model review gate — deterministic checks first (they're free), then a reviewer from a **differen

## 星数曲线

```mermaid
xychart-beta
    title "marcuspat/turbo-flow 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-07", "2026-12-18"]
    y-axis "stars" 183 --> 187
    line [185, 186, 185, 184, 185, 186, 186]
```

2026-11-19 185 → 2026-12-18 186（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `df988bfa43ad` · [字段定义](../../DATASET.md)*
