# Codeturion/unreal-api-mcp

⭐ 103 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Codeturion/unreal-api-mcp) · [官网](https://www.fuatcankoseoglu.com/) · 个人维护

**给 AI agent 提供虚幻引擎 C++ API 文档查询的 MCP 服务器**

一个 MCP 服务器，向 AI 编码工具提供按版本索引的 Unreal Engine C++ API 文档：5 个工具覆盖关键字搜索、函数签名、#include 路径解析、类参考卡与弃用警告查询，数据存于版本专属 SQLite 库，精确查找 <1ms。首次运行自动下载数据库到 ~/.unreal-api-mcp/，每周 CI 自动检测并构建新 UE 版本；也可用 ingest 模块从本地引擎安装自行构建。不覆盖第三方插件与市场资产，无需安装 Unreal Engine，需 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个 MCP 工具：搜索、签名、include 路径、类参考、弃用检查
- 按 UE 版本分库（UE 5.7 含 114,724 条记录），带该版本专属的签名与弃用提示
- 首次运行自动下载数据库，每周一 CI 自动检测并构建新版本
- 支持从本地 UE 安装用 ingest 模块自建数据库

## 适用场景

- 写 UE C++ 代码时让 agent 校验函数签名与 include 路径而非凭记忆猜测
- 查询 API 是否在新版本中弃用及替代方案
- 开发自定义 K2 节点时查询 Blueprint 图内部类（158 个 UK2Node 子类）

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L12: **MCP server that gives AI agents accurate Unreal Engine C++ API documentation. Saves tokens, context, and time. Pr
> L14: Works with Claude Code, Cursor, Windsurf, or any MCP-compatible AI tool. No Unreal Engine installation required. Ch
> L56: 3. **Serve.** All tool calls query the version-specific SQLite database. Exact lookups return in <1ms, searches in 

## 星数曲线

```mermaid
xychart-beta
    title "Codeturion/unreal-api-mcp 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-13", "2026-12-22", "2026-12-25"]
    y-axis "stars" 99 --> 104
    line [100, 101, 102, 103, 103]
```

2026-11-26 100 → 2026-12-25 103（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `df8e3e309f85` · [字段定义](../../DATASET.md)*
