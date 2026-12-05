# marcuspat/turbo-flow

⭐ 185 · Shell · MIT · 推送 2026-12-02 · [GitHub](https://github.com/marcuspat/turbo-flow) · [官网](https://www.turboflow.online/) · 个人维护

**给 AI 编码代理的跨模型审查门与治理规则包**

turbo-flow 是一个以 bash 依赖为唯一依赖的治理工具包 rig-lite，可放入任意仓库：gate.sh 先跑确定性检查，再由不同模型家族的审查代理给出 APPROVED/REVISE，fail-closed、永不自动合并；裁决写入本地 JSONL 日志并钉在对应 SHA。配套 protect.sh 分支保护、tf 命令入口、worktree 隔离、加密密钥存储、git 版本化记忆与 token 用量面板。v1–4 为围绕 Claude Code 的 agentic 开发环境，v5 起移除编排栈仅保留规则层，后继 Turbo Rig 处于私有测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨模型审查门：builder ≠ reviewer，fail-closed，裁决钉定 SHA
- protect.sh 将门裁决设为 GitHub 必需状态检查
- tokens.py 只读读取各 CLI 本地用量数据
- encrypt-at-rest 密钥管理，后端自动探测（Keychain/libsecret/age）

## 适用场景

- 让 AI 写的代码必须经另一模型家族审查后才能进入 main
- 在任意仓库一键接入 AGENTS.md 与治理脚本
- 团队追踪 gate 裁决与仓库健康状态

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10: > The rules layer, packaged as a kit you drop into any repo: `rig-lite/` — a portable governance kit. It ships no h
> L24: Turbo Flow bundles no agent and no orchestrator. It names harnesses by **role**, and works with any tool that reads
> L57: |`gate.sh`|a cross-model review gate — deterministic checks first (they're free), then a reviewer from a **differen

## 星数曲线

```mermaid
xychart-beta
    title "marcuspat/turbo-flow 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-05"]
    y-axis "stars" 175 --> 187
    line [184, 176, 185, 186, 185, 184, 185, 185]
```

2026-11-02 184 → 2026-12-05 185（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `e98cbddde978` · [字段定义](../../DATASET.md)*
