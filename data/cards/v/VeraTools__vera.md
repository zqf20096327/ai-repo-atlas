# VeraTools/vera

⭐ 155 · Rust · MIT · 推送 2026-11-18 · [GitHub](https://github.com/VeraTools/vera) · 组织维护

**面向 AI 编码 agent 的本地代码检索工具：混合排序返回符号级结果**

用 Rust 构建的本地代码检索与结构导航 CLI，兼作 MCP 服务器。索引存于项目 `.vera/` 目录，BM25 与向量检索并行执行、融合排序，可选 cross-encoder 重排，并按符号定义优先的代码感知先验调整；tree-sitter 解析 65 种语言（54 种支持 AST 分块）。以单个原生二进制分发，嵌入默认在本地 CPU 运行（potion-code），也可接 OpenAI 兼容 API；支持离线与纯关键词索引模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25+向量混合检索，融合排序并可选 cross-encoder 重排
- tree-sitter 解析 65 种语言，输出带路径/行号/符号名的结构化结果
- 单原生二进制、本地索引于 `.vera/`，无后台守护进程或数据库服务器
- 提供 MCP 服务器（7 个工具）与面向 Claude Code 等多个 agent 的 skill 集成

## 适用场景

- 让编码 agent 在陌生仓库中直接定位符号定义与调用点，减少上下文消耗
- 在终端按自然语言或符号名查询代码结构（调用方、路由、环境读取等）
- 离线或气隙环境下对代码库做纯关键词检索

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L12: **Code retrieval and structural navigation for AI coding agents, built to spend less context finding the right code
> L18: Coding agents burn context fast in unfamiliar repositories: running broad text searches, opening half-related files
> L80: Use `vera mcp` when your client is built around MCP tools, runs without general shell access, or shares a team serv

## 星数曲线

```mermaid
xychart-beta
    title "VeraTools/vera 星数(近 16 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 117 --> 158
    line [120, 121, 122, 120, 123, 125, 142, 148, 149, 150, 151, 152, 153, 154, 155, 155]
```

2026-10-27 120 → 2026-11-29 155（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `65a8f982b300` · [字段定义](../../DATASET.md)*
