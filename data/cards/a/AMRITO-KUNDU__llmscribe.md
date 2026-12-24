# AMRITO-KUNDU/llmscribe

⭐ 95 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/AMRITO-KUNDU/llmscribe) · [官网](https://llmscribe.vercel.app) · 个人维护

**为 AI 编码 agent 提供跨平台安全文件系统操作接口的 MCP 服务器**

面向 AI 编码 agent 的文件系统基础设施：以 MCP 服务器、CLI 工具和 Python 库三种形态提供 14 项结构化操作，覆盖项目树映射、字面量搜索、按行范围读取、Python/JS/Java/Go/Rust/C++ 依赖追踪、Git diff 与文件写入。写入经路径守卫、原子操作与精确字符串替换，默认遮蔽密钥，遵循 .gitignore 语义，输出确定性 JSON。本地运行，无网络访问与遥测；核心包仅依赖 pathspec，MCP 服务器与框架适配器为可选 extras。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 项操作在 MCP/CLI/Python 三种接口下行为一致
- 路径守卫、原子写入、精确字符串替换的安全文件读写
- 密钥遮蔽与 .gitignore 语义的确定性输出
- 支持 Python、JS/TS、Java、Go、Rust、C/C++ 的依赖图追踪

## 适用场景

- 让 Claude Code、Cursor 等 agent 结构化读取和修改代码库
- 控制上下文窗口：按需 map→search→read 而非塞入整个仓库
- 跨 Linux/macOS/Windows 保持 agent 文件操作行为一致
- 在 Python/LangChain 等框架中以库形式集成仓库操作能力

## 场景标签

 · 领域:开发者工具/AI agent 基础设施

## 证据(README 行号)

> L43: An MCP server, a command line tool and a Python library from one core. Works with any MCP client — Claude Code, Cur
> L55: An AI coding agent that wants to understand your repository normally has one interface: the shell. `ls`, `find`, `g
> L57: LLMScribe replaces that with fourteen structured operations that behave the same everywhere:

## 星数曲线

```mermaid
xychart-beta
    title "AMRITO-KUNDU/llmscribe 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 70 --> 97
    line [72, 75, 77, 80, 81, 82, 83, 84, 87, 88, 90, 88, 92, 93, 94, 95, 95]
```

2026-11-25 72 → 2026-12-24 95（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `1faa8612e929` · [字段定义](../../DATASET.md)*
