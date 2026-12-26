# CloudLLM-ai/mentisdb

⭐ 94 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/CloudLLM-ai/mentisdb) · [官网](https://mentisdb.com) · 组织维护

**给 AI agent 提供持久记忆与版本化技能注册的守护进程**

MentisDB 是面向 AI agent 的语义记忆引擎和版本化技能注册表，以本地守护进程形式运行，提供 MCP、REST 与仪表盘三种接口。记忆以追加式哈希链存储思想条目，支持按 agent、类型、标签、时间窗口过滤查询；技能注册表以类 git 方式保存不可变版本（unified diff），上传需 Ed25519 密钥签名，历史可重建，技能可按链私有。支持多 agent 写入同一链、上下文重载检查点、会话恢复与 fleets 协调。提供 cargo、预编译二进制与 Docker 三种安装方式，二进制分标准版与 -compat 版以适配不同 glibc。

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

- 追加式哈希链记忆存储，可跨上下文重置、模型更换持久保留
- 类 git 的技能注册表：版本化 diff、Ed25519 签名、可审计撤销
- 通过 MCP 接入 Claude Code、Codex、Copilot CLI、Cursor 等多种客户端共享同一记忆
- 本地 ONNX 嵌入（FastEmbed）支持语义向量检索

## 适用场景

- 让多个 AI 编码工具共享同一个项目记忆
- 多 agent 编排时共享上下文并沉淀经验教训
- 团队项目中断后恢复工作状态而无需重新解释背景

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: MentisDB is a **durable semantic memory engine and versioned skill registry** for AI agents — a persistent, hash-cha
> L11: **Harness Swapping** — the same durable memory works across every AI coding environment. Connect Claude Code, OpenA
> L148: |Ports|`9471` MCP (HTTP), `9472` REST (HTTP), `9475` dashboard (HTTPS). HTTPS MCP/REST (`9473`/`9474`) are off in 

## 星数曲线

```mermaid
xychart-beta
    title "CloudLLM-ai/mentisdb 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-23", "2026-12-26"]
    y-axis "stars" 91 --> 95
    line [92, 93, 94, 94]
```

2026-11-27 92 → 2026-12-26 94（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `fa735dba58c4` · [字段定义](../../DATASET.md)*
