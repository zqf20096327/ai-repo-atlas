# pkill37/gitshaman.com

⭐ 79 · TypeScript · 推送 2026-12-03 · [GitHub](https://github.com/pkill37/gitshaman.com) · [官网](https://gitshaman.com) · 个人维护

**面向 Git 仓库的语义代码浏览与结构化检索 CLI**

静态优先的 Next.js 源码浏览器与配套 CLI：Rust 核心解析 C/C++/Rust/Go/Python/JS/TS/Java/PHP 等语言，构建符号与调用索引；查询默认不做嵌入请求，仅返回带引用、受 token 预算约束的源码片段。提供结构/混合/定义/调用者等多种查询模式、本地浏览器工作区、MCP 只读工具服务，嵌入为可选项（默认 Ollama）。构建需 Git 与 Node.js 22.22.2+，从源码构建还需 Rust 工具链与 WASM target；打包的 CLI 归档内置原生可执行文件与浏览器运行时，终端用户无需 Rust。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 核心多语言解析，构建符号/调用索引，默认无模型请求
- MCP stdio 服务提供 10 个只读 agent 工具
- 可选嵌入：默认 Ollama embeddinggemma，支持 OpenRouter 配置
- 通过 GitHub PR 向公共语料库贡献仓库快照

## 适用场景

- 在自己的 Git 仓库中做结构化代码检索与符号导航
- 为编码 agent 提供只读的仓库查询 MCP 服务
- 在 token 预算内获取带引用的代码上下文

## 场景标签

 · 领域:开发者工具/代码智能

## 证据(README 行号)

> L60: |`gitshaman mcp`|Serve read-only agent tools over stdio.|
> L117: `references`, `callers`, `callees`, `read`, `status`, `files`, `symbols`, and `search`. All are read-only. Query a

## 星数曲线

```mermaid
xychart-beta
    title "pkill37/gitshaman.com 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-10", "2026-12-05", "2026-12-07"]
    y-axis "stars" 76 --> 80
    line [77, 78, 79, 79]
```

2026-11-07 77 → 2026-12-07 79（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b1832a8ce9a9` · [字段定义](../../DATASET.md)*
