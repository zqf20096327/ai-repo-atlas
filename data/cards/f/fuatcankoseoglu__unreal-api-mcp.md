# fuatcankoseoglu/unreal-api-mcp

⭐ 104 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/fuatcankoseoglu/unreal-api-mcp) · [官网](https://www.fuatcankoseoglu.com/) · 个人维护

**给 AI agent 提供虚幻引擎 C++ API 文档查询的 MCP 服务器**

MCP 服务器，为 AI agent 提供虚幻引擎 C++ API 文档的本地 SQLite 查询：按版本下载预构建数据库（UE 5.5–5.8），提供 5 个工具（关键词搜索、函数签名、include 路径解析、类参考、弃用检查），无需安装虚幻引擎。版本可经环境变量或 .uproject 文件自动检测；每周 CI 自动构建新版本数据库。不覆盖第三方插件与商城资产。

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

- 5 个 MCP 工具：搜索、签名查询、include 解析、类参考、弃用检查
- 按 UE 版本分库（UE 5.7 约 11.4 万条记录），新版本每周自动构建
- 版本检测支持环境变量、.uproject EngineAssociation 字段与默认值
- 支持从本地 UE 安装自行构建数据库

## 适用场景

- 在 Claude Code / Cursor 中编写 UE C++ 时代查签名与 include 路径
- 检查所用 API 是否已弃用及其替代方案
- 离线查询引擎内置模块与插件 API，无需安装 UE

## 场景标签

 · 领域:游戏开发/AI 开发工具

## 证据(README 行号)

> L12: **MCP server that gives AI agents accurate Unreal Engine C++ API documentation. Saves tokens, context, and time. Pr
> L14: Works with Claude Code, Cursor, Windsurf, or any MCP-compatible AI tool. No Unreal Engine installation required. Ch
> L56: 3. **Serve.** All tool calls query the version-specific SQLite database. Exact lookups return in <1ms, searches in 

## 星数曲线

```mermaid
xychart-beta
    title "fuatcankoseoglu/unreal-api-mcp 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-30"]
    y-axis "stars" 103 --> 105
    line [104, 104]
```

2026-12-27 104 → 2026-12-30 104（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `089648fd307a` · [字段定义](../../DATASET.md)*
