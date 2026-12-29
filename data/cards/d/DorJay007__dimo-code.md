# DorJay007/dimo-code

⭐ 4 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/DorJay007/dimo-code) · 个人维护 · 中文 README

**纯 Rust 单二进制 AI 编码 Agent CLI，BYOK 接入多种协议**

面向终端开发者的命令行 AI 编码代理，以单个跨平台二进制分发，不依赖 Node.js/Python 运行时。核心机制包括：openai_responses / openai_compatible / anthropic / gemini_ai_studio 四种协议适配器与主/辅/子代理多模型路由；本地离线 Tree-sitter AST 索引配合 BM25+向量混合检索与调用图查询；append-only 提示缓存治理与缓存命中遥测；stdio MCP 客户端、4 级权限、跨文件原子事务（预览/撤销）；以及供 CI 与脚本使用的 headless exec JSONL 模式。配置走环境变量或 JSON 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 单二进制，零 Node.js/Python 运行时依赖，workspace 级 forbid(unsafe_code)
- 四种协议 BYOK 适配与 primary/aux/subagent 多模型角色路由
- 离线 Tree-sitter 代码索引：BM25+向量混合检索与 3 跳符号调用图
- stdio MCP 客户端、跨文件原子事务（/txn undo）与 headless exec JSONL 自动化

## 适用场景

- 在终端用自有 API Key 驱动编码代理完成代码阅读与修改
- 在 CI 流水线/脚本中用 headless 模式做无人值守代码任务
- 离线检索大型代码库的符号定义与调用关系
- 通过 MCP 接入外部工具服务器并按权限分级授权

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Dimo Code — Pure-Rust AI Coding Agent CLI (BYOK · macOS/Linux/Windows Single Binary)
> L21: - **Pure-Rust AI Coding Agent CLI (macOS/Linux/Windows Single Binary)**: Workspace-wide `#![forbid(unsafe_code)]` w
> L22: - **Multi-Protocol BYOK Support & DeepSeek Context Caching**: Native adapters for `openai_responses`, `openai_compa

## 星数曲线

```mermaid
xychart-beta
    title "DorJay007/dimo-code 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-26 3 → 2026-12-29 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `749f0f21ca3f` · [字段定义](../../DATASET.md)*
