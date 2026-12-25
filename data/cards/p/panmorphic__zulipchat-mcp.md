# panmorphic/zulipchat-mcp

⭐ 33 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/panmorphic/zulipchat-mcp) · [官网](https://pypi.org/project/zulipchat-mcp/) · 组织维护

**连接 MCP 客户端与 Zulip 的消息读写搜索服务器**

本地运行的 MCP 服务器，让 Claude Code、Codex、Copilot、Cursor 等 MCP 客户端读取、搜索、发送和总结 Zulip 消息。支持只读模式、仅公开频道模式等权限限制，内置反提示注入的内容标记、同名消歧、重复消息拦截与本地变更日志。另提供桥接功能，使编码 agent 拥有独立 Zulip bot，可通过 ACP 协议与多种 agent 交互。经 uv/PyPI 安装，需 Zulip API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- read-only 与 --public-only 等权限限制模式
- 外部内容标记降低提示注入风险，本地记录变更日志
- 编码 agent 桥接：Zulip bot 经 Agent Client Protocol 与 agent 交互
- 提供 setup wizard 为多个客户端写入配置

## 适用场景

- 用自然语言询问 Zulip 错过的消息与线程结论
- 让 agent 搜索历史讨论并起草回复
- 通过 Zulip 私信远程驱动本机编码 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: An MCP server that lets Claude Code, Codex,
> L11: Zulip. It runs on your machine and talks only to your Zulip
> L98: The package also has a bridge that gives a coding agent on your machine its own

## 星数曲线

```mermaid
xychart-beta
    title "panmorphic/zulipchat-mcp 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-12-24 33 → 2026-12-25 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e975dd165657` · [字段定义](../../DATASET.md)*
