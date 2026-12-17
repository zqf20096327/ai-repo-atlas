# jlt-commons/jolt-nrepl-mcp

⭐ 3 · Clojure · EPL-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/jlt-commons/jolt-nrepl-mcp) · 个人维护

**让编码代理在持久 nREPL 会话中评估与编辑 Clojure 代码的 MCP 服务器**

用 Jolt 编写的 MCP 服务器，让编码代理连接持久 nREPL 会话：评估代码、加载文件、运行 clojure.test、修复语法并做结构化编辑，命名空间在多次评估间保持。提供 10 余个工具，含服务器启停、连接管理、打印上限与超时中断机制。以 Claude Code 与 Kimi Code 插件分发，也可作为独立二进制运行；依赖 jolt-lsp 做语法修复，启动约 0.3 秒。仅面向 Clojure/Jolt 项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | EPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久 nREPL 会话中的逐表单求值，命名空间跨求值保持
- 发送前语法修复：闭合截断、修剪多余括号、拒绝不可读代码
- 支持 Jolt 与 JVM 两类 nREPL 服务器，含测试运行与补全工具
- 以 Claude Code/Kimi Code 插件或独立二进制（macOS arm64/Linux x86_64）分发

## 适用场景

- 让 Claude Code 在 REPL 会话中交互式开发 Clojure 项目
- 代理自动运行测试并读取失败上下文与期望/实际输出
- 代理对 Clojure 源码做括号结构化编辑前先校验语法

## 场景标签

 · 领域:开发工具/编程语言生态

## 证据(README 行号)

> L3: An MCP server, written in Jolt, that lets a coding agent work in a persistent
> L5: make structural edits to Clojure source. Ships as a Claude Code plugin (and a
> L13: ## Tools

## 星数曲线

```mermaid
xychart-beta
    title "jlt-commons/jolt-nrepl-mcp 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `17bd0d47526b` · [字段定义](../../DATASET.md)*
