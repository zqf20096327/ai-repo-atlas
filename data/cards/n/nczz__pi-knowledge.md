# nczz/pi-knowledge

⭐ 38 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/nczz/pi-knowledge) · [官网](https://www.npmjs.com/package/pi-knowledge) · 个人维护

**为 Pi 等编码 agent 提供本地 RAG 项目知识库服务**

面向 Pi、OMP 及 MCP 兼容编码 agent 的本地优先 RAG 知识服务器：将代码库、文档、PDF、URL、笔记索引为持久知识库，通过常驻 daemon 共享。检索采用 BM25 + 语义向量加权融合，支持 AST 代码分块、符号/配置键/标题精确查找、可选 cross-encoder 重排、索引质量诊断（knowledge_doctor）与大项目断点续传式索引。本地嵌入默认无 API key；MCP 通道默认只读并带能力开关。npm 分发，支持 Pi/OMP 扩展与独立 MCP 命令两种接入方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25 与语义向量的加权混合检索，支持 fast/semantic/hybrid/deep 等模式选择
- 代码感知 AST 分块（TS/JS/Py/Go/Rust/Java/Bash/C/C++/QML）与符号级精确查找
- 本地嵌入运行，无需 API key；MCP 传输默认只读并带鉴权 token
- 增量重索引、文件监听自动更新与 stuck-job 诊断

## 适用场景

- 让编码 agent 跨会话保留项目代码与文档的可检索记忆
- 大型仓库超出上下文窗口时按需检索相关知识片段
- 在本地离线环境下索引私有源码而不外发数据

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: Local-first RAG knowledge server for Pi, OMP, and MCP-compatible coding agents.
> L5: Index your codebase, docs, PDFs, URLs, and notes into persistent knowledge bases shared through a profile daemon. `p
> L7: Pi and OMP use the packaged extension entry with their native hooks and tool guidance. External agents use the stand

## 星数曲线

```mermaid
xychart-beta
    title "nczz/pi-knowledge 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-26", "2026-11-28", "2026-12-19"]
    y-axis "stars" 35 --> 40
    line [36, 38, 39, 38, 38]
```

2026-11-20 36 → 2026-12-19 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0d3e05420668` · [字段定义](../../DATASET.md)*
