# govinargo-labs/cheesedb

⭐ 20 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/govinargo-labs/cheesedb) · [官网](https://cheesedb.dev) · 组织维护

**为 AI agent 记忆设计的可溯源、可撤销嵌入式数据库**

Go 编写的嵌入式数据库引擎，面向 AI agent 记忆场景：每条记忆必须记录来源，一次 recall 调用可沿依赖链删除某来源衍生的全部结论，并从磁盘物理擦除文本与向量；记录经哈希链防篡改，agent 间按 token 隔离。可选配 embedding 模型实现语义搜索与自然语言提问。提供 Go 库、cheesedb 命令行、MCP 服务器、HTTP 服务器（Docker/Helm）与 Python 客户端。当前为 preview 状态，未经独立安全审计，API 与磁盘格式在 v1.0 前可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一次 recall 沿记忆依赖链撤销到最后一层结论，毫秒级完成
- Erase 从磁盘字节层面擦除文本与搜索向量，附 find 命令验证
- 记录经哈希链串联，打开时自动校验篡改
- 每个 agent 通过独立 token 隔离，防提示注入横向访问

## 适用场景

- agent 从网页学到错误信息后，一键撤销该来源及其衍生结论
- 用户要求删除数据时，证明记忆已被物理擦除
- 多 agent 共享存储时保证相互隔离
- 为 agent 记忆提供可审计的来源追溯（Trace）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L6:  A database engine purpose-built for AI memory.
> L36: Written in Go with the standard library only. Use it as an embedded Go library, from the `cheesedb` command, from C

## 星数曲线

```mermaid
xychart-beta
    title "govinargo-labs/cheesedb 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-20", "2026-12-26", "2026-12-31"]
    y-axis "stars" 13 --> 21
    line [14, 15, 17, 18, 19, 20, 20]
```

2026-12-02 14 → 2026-12-31 20（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `41821ee12d7c` · [字段定义](../../DATASET.md)*
