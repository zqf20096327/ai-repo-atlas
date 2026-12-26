# abrahamADSK/flame-mcp

⭐ 10 · Python · MIT · 推送 2026-10-08 · [GitHub](https://github.com/abrahamADSK/flame-mcp) · 个人维护

**用自然语言通过 Claude 控制 Autodesk Flame 的 MCP 服务器**

通过 Python 桥接层把 Claude 接入 Autodesk Flame：Flame 内的 hook 启动受限 Unix socket 服务器执行 Python 代码，MCP 服务器把自然语言翻译成 Flame API 调用并实时执行。暴露 39 个工具，覆盖剪辑/库/时间线/项目查询与操作，内置基于 ChromaDB 的 Flame 文档语义 RAG 检索、概念静态映射与自学习模式索引，提供 /undo、/wrong 等纠错命令。仅支持 macOS 与 Flame 2025+，项目自述为实验性质、与 Autodesk 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 39 个 MCP 工具，覆盖 Flame 库/reel/clip/项目/日志的查询与操作
- Unix socket 桥接（UID 校验与 0600 权限），无 TCP 传输
- Flame 文档 RAG 语义检索与 learn_pattern 自学习索引
- 支持 Claude Code/Claude Desktop/Cowork 三种接入环境及 Ollama 本地推理

## 适用场景

- 在 Flame 中用对话指令批量删除/创建 reel 与库
- 查询项目帧率、clip 元数据与媒体路径
- 执行操作后用 /undo 与 /wrong 纠正模型行为

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: > Control Autodesk Flame with natural language using Claude and the Model Context Protocol (MCP).
> L17: `flame-mcp` connects Claude to Autodesk Flame via a lightweight Python bridge. Type what you want to do in plain la
> L30: **`src/flame_mcp/server.py`** — An MCP server that Claude launches. It exposes tools that Claude can call by name, 

## 星数曲线

```mermaid
xychart-beta
    title "abrahamADSK/flame-mcp 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-19 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ed1ab5ee66d4` · [字段定义](../../DATASET.md)*
