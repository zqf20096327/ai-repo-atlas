# Anon4You/Laudacode

⭐ 13 · Rust · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Anon4You/Laudacode) · [官网](https://termuxvoid.github.io/tool.html?name=laudacode) · 个人维护

**面向终端的 Rust 编码代理，专为 Termux/Android 优化**

以单个 Rust 二进制分发的终端编码代理：读取/编辑/搜索代码、运行命令、查询语言服务器、抓取网页，全部改动经可配置审批规则约束。无 Node.js 运行时与 OpenSSL 依赖，走 rustls，连接任意 OpenAI 兼容 API，内置免密钥预设。支持三种审批模式、逐工具权限、工作区越界防护、多轮回滚、MCP/LSP 集成与 JSONL 结构化日志。提供 TUI、exec 单任务模式与 JSON 事件输出，覆盖 Termux/Android、Linux 与 macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三档审批模式（suggest/auto-edit/full-auto）与逐工具 glob 权限规则
- 接入任意 stdio MCP 服务器与 LSP 语言服务器
- 子代理机制：planner/researcher/coder/reviewer/tester 隔离上下文分工
- 免密钥预设 powerbrain 与 aitopia，装完即可用

## 适用场景

- 在 Android/Termux 上进行终端内 AI 辅助编码
- 对文件编辑和 shell 命令执行保留人工审批的代码生成流程
- 通过 MCP 扩展工具并集成自有语言服务器诊断

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A terminal-native AI coding agent built in Rust.**
> L17: Laudacode is a coding agent that runs entirely in your terminal. It reads the
> L22: It is distributed as a single Rust binary. There is no Node.js runtime, no

## 星数曲线

```mermaid
xychart-beta
    title "Anon4You/Laudacode 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-27", "2026-12-28"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-07 11 → 2026-12-28 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e80d92257c04` · [字段定义](../../DATASET.md)*
