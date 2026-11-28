# CloudLLM-ai/mentisdb

⭐ 92 · Rust · MIT · 推送 2026-11-24 · [GitHub](https://github.com/CloudLLM-ai/mentisdb) · [官网](https://mentisdb.com) · 组织维护

**给 AI agent 提供持久记忆与版本化技能注册的守护进程**

MentisDB 是面向 AI agent 的持久语义记忆引擎与版本化技能注册表：以 append-only、哈希链方式存储语义分型的思考记录，技能以类 git 的不可变版本存储（Ed25519 签名、diff 存储、历史可重建）。通过 MCP/REST 供 Claude Code、Codex、Copilot CLI 等宿主共享同一记忆；提供安装向导、TUI 界面、仪表盘与 bearer token 等安全配置。以 cargo 安装、预编译二进制或 Docker 镜像分发。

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

- append-only 哈希链记忆日志，跨上下文重置与模型切换保留知识
- 类 git 的技能版本注册表，上传需 Ed25519 签名，历史版本可重建
- 多 agent 共享同一链，按 agent 身份/类型/标签/时间过滤查询
- 提供 MCP、REST、HTTPS 端口与 HTTPS 仪表盘

## 适用场景

- 让多个编码 agent（Claude Code/Codex 等）共享同一份项目记忆
- 多 agent 编排团队逐波并行协作并沉淀经验
- 项目交接时新成员或新 agent 直接继承历史决策与教训

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: MentisDB is a **durable semantic memory engine and versioned skill registry** for AI agents — a persistent, hash-cha
> L11: **Harness Swapping** — the same durable memory works across every AI coding environment. Connect Claude Code, OpenA

## 星数曲线

```mermaid
xychart-beta
    title "CloudLLM-ai/mentisdb 星数(近 6 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-11-06", "2026-11-08", "2026-11-21", "2026-11-28"]
    y-axis "stars" 86 --> 93
    line [87, 90, 87, 91, 92, 92]
```

2026-10-26 87 → 2026-11-28 92（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `da8b87cf5746` · [字段定义](../../DATASET.md)*
