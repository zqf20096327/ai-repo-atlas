# CloudLLM-ai/mentisdb

⭐ 94 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/CloudLLM-ai/mentisdb) · [官网](https://mentisdb.com) · 组织维护

**给 AI agent 提供持久记忆与版本化技能注册表**

为 AI agent 提供持久语义记忆与版本化技能注册表的守护进程：以追加式哈希链日志存储带类型的思想记录，技能按类 git 方式版本化（不可变版本、Ed25519 签名上传、可撤销/弃用）。支持多 agent 共享同一记忆链、上下文压缩后写入/重载检查点、跨 Claude Code/Codex/Copilot CLI 等多个编码工具共用同一后台。安装方式含 cargo 源码编译、GitHub 预编译二进制与 Docker 镜像；提供 MCP/REST 接口、TUI 与仪表盘，容器化部署需配置 bearer token/PIN 才可暴露到主机之外。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 追加式哈希链记忆日志，跨上下文重置、模型更换持久保留
- 类 git 的技能注册表：不可变版本、diff 存储、Ed25519 签名与审计历史
- 通过 mentisdb wizard/setup 对接多个 AI 编码工具共享同一记忆
- 多 agent 舰队共享同一链并回写经验，支持按身份/类型/时间过滤查询

## 适用场景

- 让多个编码 agent（Claude Code/Codex/Cursor 等）共享项目记忆
- 上下文窗口填满后通过 Summary 检查点无缝续接工作
- 把团队踩坑经验写成技能并版本化，新成员或新 agent 直接继承
- 编排多 agent 并行舰队并汇总各 agent 的经验教训

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: MentisDB is a **durable semantic memory engine and versioned skill registry** for AI agents — a persistent, hash-cha
> L11: **Harness Swapping** — the same durable memory works across every AI coding environment. Connect Claude Code, OpenA
> L184: Connect your local AI tools the fast way:

## 星数曲线

```mermaid
xychart-beta
    title "CloudLLM-ai/mentisdb 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-23", "2026-12-25"]
    y-axis "stars" 91 --> 95
    line [92, 93, 94, 94]
```

2026-11-26 92 → 2026-12-25 94（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `86d604880d49` · [字段定义](../../DATASET.md)*
