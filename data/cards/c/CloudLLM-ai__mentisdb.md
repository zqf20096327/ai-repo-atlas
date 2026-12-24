# CloudLLM-ai/mentisdb

⭐ 94 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/CloudLLM-ai/mentisdb) · [官网](https://mentisdb.com) · 组织维护

**为 AI agent 提供持久记忆与版本化技能注册表的守护进程**

以 Rust 编写的守护进程，为 AI agent 提供追加式、哈希链的语义记忆日志，以及类 Git 的技能注册表：每次上传生成不可变新版本，可用 Ed25519 密钥签名以验证来源。支持上下文重置后恢复会话、多 agent 共享同一记忆链、技能跨项目演进。通过 MCP（HTTP 9471）与 REST（9472）接入，兼容 Claude Code、Codex、Copilot CLI、Cursor 等 MCP 主机；提供 TUI 仪表板、Docker 镜像与预编译二进制。容器默认无鉴权，README 强调端口须发布在回环地址并配置令牌/PIN。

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

- 追加式哈希链记忆日志，跨上下文重置、模型更换保留知识
- 类 Git 的不可变技能版本注册表，Ed25519 签名验证上传来源
- 多 agent 共享记忆链，支持舰队式编排与按 agent/类型/时间过滤查询
- 提供 MCP/REST 接口与接入向导（mentisdb wizard / setup）

## 适用场景

- 让多个编码 agent 共享同一份项目记忆与经验教训
- agent 上下文窗口写满后加载摘要检查点继续工作
- 团队沉淀可版本化、可审计的 agent 技能库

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
    x-axis ["2026-11-25", "2026-12-09", "2026-12-23", "2026-12-24"]
    y-axis "stars" 91 --> 95
    line [92, 93, 94, 94]
```

2026-11-25 92 → 2026-12-24 94（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `65ac55e08523` · [字段定义](../../DATASET.md)*
