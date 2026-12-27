# CloudLLM-ai/mentisdb

⭐ 94 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/CloudLLM-ai/mentisdb) · [官网](https://mentisdb.com) · 组织维护

**给 AI agent 提供持久记忆与版本化技能注册表的守护进程**

以 Rust 编写的守护进程，提供追加式、哈希链的语义记忆日志与类 Git 的技能注册表：agent 在上下文窗口写满时写入 Summary 检查点并可恢复会话；技能每次上传生成不可变版本（以 diff 存储），支持 Ed25519 签名与按 chain 私有化。通过 MCP/REST 接口供 Claude Code、Codex、Copilot CLI 等多宿主共用同一记忆，支持多 agent 读写同一链。提供预编译二进制、Docker 镜像与 TUI 仪表盘；容器默认无认证，需按文档设置 loopback 端口与 bearer token。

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

- 追加式哈希链记忆日志，跨上下文重置与模型切换保留知识
- 类 Git 技能注册表：不可变版本、diff 存储、Ed25519 签名与审计历史
- 通过 MCP 守护进程让多个 AI 编码工具共享同一记忆
- 多 agent 舰队共享写入同一链，按 agent_id/类型/标签/时间过滤查询

## 适用场景

- 让多个 AI 编码工具（Claude Code、Codex、Cursor 等）共享项目记忆
- agent 跨会话恢复项目进度与历史决策
- 管理多 agent 并行协作时的经验沉淀与技能版本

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
    x-axis ["2026-11-28", "2026-12-09", "2026-12-23", "2026-12-27"]
    y-axis "stars" 91 --> 95
    line [92, 93, 94, 94]
```

2026-11-28 92 → 2026-12-27 94（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b9c5519eb15d` · [字段定义](../../DATASET.md)*
