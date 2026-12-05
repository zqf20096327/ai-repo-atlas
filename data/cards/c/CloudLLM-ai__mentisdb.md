# CloudLLM-ai/mentisdb

⭐ 92 · Rust · MIT · 推送 2026-12-02 · [GitHub](https://github.com/CloudLLM-ai/mentisdb) · [官网](https://mentisdb.com) · 组织维护

**给 AI agent 提供持久记忆与版本化技能注册库的引擎**

MentisDB 以守护进程形式为 AI 编码代理提供两类存储：append-only 的哈希链式语义记忆日志，以及类 git 的技能版本注册库（每次上传为新不可变版本，可用 Ed25519 密钥签名）。支持上下文压缩时的 Summary 检查点、会话恢复、多 agent 共享同一 chain、以及跨工具接入：通过 MCP 协议连接 Claude Code、Codex、Copilot CLI、Cursor 等。安装方式含 cargo 源码编译、GitHub Release 预编译二进制与 Docker/GHCR 镜像，Docker 部署文档强调回环端口发布与 bearer token 认证。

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

- append-only 哈希链记忆日志与类 git 技能版本注册库
- 通过 MCP 连接 Claude Code、Codex、Copilot CLI、Cursor 等多个宿主共享同一记忆
- Ed25519 签名的技能上传与不可变版本历史
- 提供 cargo、预编译二进制、Docker/Compose 三种部署方式

## 适用场景

- 让多个 AI 编码代理共享跨会话的项目记忆与决策记录
- 多 agent 编排时 specialists 预热共享上下文并回写经验
- 对 agent 技能做带审计历史的版本管理与撤销

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: MentisDB is a **durable semantic memory engine and versioned skill registry** for AI agents — a persistent, hash-cha
> L11: **Harness Swapping** — the same durable memory works across every AI coding environment. Connect Claude Code, OpenA

## 星数曲线

```mermaid
xychart-beta
    title "CloudLLM-ai/mentisdb 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-21", "2026-12-05"]
    y-axis "stars" 86 --> 93
    line [90, 87, 91, 92, 92]
```

2026-11-02 90 → 2026-12-05 92（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `26d5cbb95204` · [字段定义](../../DATASET.md)*
