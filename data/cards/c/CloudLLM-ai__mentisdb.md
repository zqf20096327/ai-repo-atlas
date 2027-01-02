# CloudLLM-ai/mentisdb

⭐ 94 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/CloudLLM-ai/mentisdb) · [官网](https://mentisdb.com) · 组织维护

**给 AI agent 提供持久记忆与版本化技能注册的守护进程**

MentisDB 以 Rust 守护进程形式运行，为 AI agent 提供追加式、哈希链的语义记忆日志与类 git 的技能版本注册表：每次技能上传生成不可变版本并以 Ed25519 签名，历史可回溯；支持多 agent 共享同一记忆链、按 agent 身份/类型/时间过滤查询，并提供 MCP 与 REST 接口。可接入 Claude Code、Codex、Copilot CLI、Cursor 等 MCP 客户端，提供 cargo、预编译二进制与 Docker 三种安装方式；无认证时绑定需注意仅发布到 loopback。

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

- 追加式哈希链记忆日志，跨上下文重置与模型切换持久化
- 类 git 技能注册表：不可变版本、diff 存储、Ed25519 签名溯源
- 通过 MCP/REST 接口接入多种 AI 编码工具共享同一记忆
- 提供预编译二进制、cargo install 与 Docker 镜像（含本地嵌入功能）

## 适用场景

- 多 agent 协作时共享项目决策与踩坑记录
- 上下文窗口填满后从检查点恢复继续工作
- 团队沉淀可版本化、可审计的 agent 技能库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: MentisDB is a **durable semantic memory engine and versioned skill registry** for AI agents — a persistent, hash-cha
> L11: **Harness Swapping** — the same durable memory works across every AI coding environment. Connect Claude Code, OpenA

## 星数曲线

```mermaid
xychart-beta
    title "CloudLLM-ai/mentisdb 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-23", "2027-01-02"]
    y-axis "stars" 91 --> 95
    line [92, 93, 94, 94]
```

2026-12-04 92 → 2027-01-02 94（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4d64bd179e32` · [字段定义](../../DATASET.md)*
