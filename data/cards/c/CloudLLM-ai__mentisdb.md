# CloudLLM-ai/mentisdb

⭐ 94 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/CloudLLM-ai/mentisdb) · [官网](https://mentisdb.com) · 组织维护

**为 AI agent 提供持久记忆与版本化技能注册库**

MentisDB 是面向 AI agent 的持久语义记忆引擎与版本化技能注册中心：以 append-only、哈希链式的记忆日志存储带语义类型的 thought，通过可替换存储适配层访问；技能注册表以 git 风格的不可变版本存储 agent 指令包，每次上传为新版本（存为 unified diff），支持 Ed25519 签名与链级私有技能。代理在上下文耗尽时写入 Summary 检查点并可恢复会话；多 agent 共享同一链实现协同。以 Rust daemon 形式提供，经 MCP/REST 暴露，支持 cargo 安装、预编译二进制与 Docker 镜像。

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

- append-only 哈希链记忆日志与可替换存储适配层
- git 风格技能注册表：不可变版本、Ed25519 签名、链级私有技能
- Summary 检查点与 Session Resurrection 跨上下文恢复
- MCP/REST 接入，向导式连接多种 AI 编码工具

## 适用场景

- 让多个编码 agent（Claude Code、Codex 等）共享同一持久记忆
- 管理 agent 技能的版本化更新与审计历史
- 多 agent 编排中共享协调与经验沉淀

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: MentisDB is a **durable semantic memory engine and versioned skill registry** for AI agents — a persistent, hash-cha
> L11: **Harness Swapping** — the same durable memory works across every AI coding environment. Connect Claude Code, OpenA
> L148: |Ports|`9471` MCP (HTTP), `9472` REST (HTTP), `9475` dashboard (HTTPS). HTTPS MCP/REST (`9473`/`9474`) are off in 

## 星数曲线

```mermaid
xychart-beta
    title "CloudLLM-ai/mentisdb 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-23", "2026-12-31"]
    y-axis "stars" 91 --> 95
    line [92, 93, 94, 94]
```

2026-12-02 92 → 2026-12-31 94（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `35419c272ff2` · [字段定义](../../DATASET.md)*
