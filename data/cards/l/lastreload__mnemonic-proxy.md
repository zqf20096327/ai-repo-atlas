# lastreload/mnemonic-proxy

⭐ 83 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/lastreload/mnemonic-proxy) · [官网](https://lastreload.github.io/mnemonic-proxy/) · 个人维护

**为本地模型编码代理做上下文管理的代理：原文归档按需召回**

位于编码代理与模型服务器之间的本地代理：旧工具输出移出提示窗口，原文逐字存入 SQLite 归档，模型通过代理提供的 recall 工具按需检索回读；支持会话分段 handoff，以及在支持保存引擎状态的服务器上快速恢复长会话。兼容 OpenAI 兼容接口的模型服务器与多种编码代理，需将代理指向本代理地址并关闭代理自身的自动压缩。数据全部留在本地，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 旧工具输出逐字归档到本地 SQLite，不摘要不丢弃
- 模型通过 recall 工具检索并读回归档原文
- 支持保存引擎状态的服务器实现秒级会话恢复
- 提供 uvx demo 一分钟内演示归档与召回流程

## 适用场景

- 本地小上下文窗口模型跑数小时编码会话
- 避免自动压缩导致摘要套摘要、重复做已完成工作
- 会话中断后快速恢复长对话继续工作

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L16: Mnemonic Proxy works differently. It sits between your agent and your model server. Old tool outputs leave the
> L60: The proxy does not run a model itself. It talks to your server.

## 星数曲线

```mermaid
xychart-beta
    title "lastreload/mnemonic-proxy 星数(近 19 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-30"]
    y-axis "stars" 8 --> 89
    line [26, 30, 37, 42, 44, 14, 57, 62, 65, 67, 69, 71, 72, 75, 77, 80, 81, 82, 83]
```

2026-10-28 26 → 2026-11-30 83（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `2a8618c19cf5` · [字段定义](../../DATASET.md)*
