# RyanShook/muse-cli-bridge

⭐ 3 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/RyanShook/muse-cli-bridge) · 个人维护

**把个人 Muse 助手接入终端编码工具的本地桥接器**

非官方的本地桥接工具：在 127.0.0.1:8787/v1 运行一个 OpenAI 兼容 shim（构建于非官方 muse-cli 客户端之上），把用户在 muse.ai 的个人 Muse agent 暴露为模型端点（模型名 muse-personal），供 OpenCode、Goose、Pi、Aider 等编码工具直接接入。回复流式返回，工具调用以提示协议翻译为 OpenAI tool_calls 格式，由本地 harness 在权限门控下执行。依赖 Meta 非官方逆向接口，可能随时失效；需 Muse 账号、Python 3.10+ 与一个 harness。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 OpenAI 兼容端点，任何可设自定义 base URL 的客户端均可接入
- 复用个人 Muse agent 的记忆与上下文（单一持久线程）
- 为 OpenCode/Goose/Pi/Aider 提供现成启动器与隔离配置
- 提示中介的工具调用协议，本地 harness 权限门控下执行

## 适用场景

- 在终端编码工具中使用带个人记忆的 Muse 助手
- 让 Muse agent 通过本地 harness 执行 shell 与文件操作
- 为自定义 OpenAI 兼容客户端接入 Muse 提供本地端点

## 场景标签

`模型网关` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L9: **muse-cli-bridge is an unofficial localhost bridge that connects your personal Muse agent, the Muse assistant you u
> L19: Under the hood it is a localhost OpenAI-compatible API shim, bridge, and gateway built on muse-cli: any terminal CL

## 星数曲线

```mermaid
xychart-beta
    title "RyanShook/muse-cli-bridge 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3d8bed77312b` · [字段定义](../../DATASET.md)*
