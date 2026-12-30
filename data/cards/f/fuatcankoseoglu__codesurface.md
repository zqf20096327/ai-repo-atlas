# fuatcankoseoglu/codesurface

⭐ 21 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/fuatcankoseoglu/codesurface) · [官网](https://www.fuatcankoseoglu.com/) · 个人维护

**为 AI 编码工具索引代码库公共 API 的 MCP 服务器**

一个 MCP 服务器：启动时解析 C#、C++ 头文件、Go、Java、Python、TypeScript/JavaScript 源码，抽取公共类、方法、属性、字段、事件并建立索引，通过 5 个工具（search、get_signature、get_class、get_stats、reindex）以紧凑响应提供给 Claude Code、Cursor、Windsurf 等 MCP 兼容客户端。每条记录带行号区间，供 agent 定点读取；支持 .codesurfaceignore 与 --exclude 过滤、多项目实例、基于 mtime 的增量重建。需 Python 3.10+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 启动时索引代码库公共 API，经 5 个 MCP 工具返回紧凑结果
- 支持 6 类语言的自动检测解析，含 C++ 头文件
- 记录带 line_start/line_end，支持定点读取替代整文件读取
- 基于 mtime 的增量 reindex，查询未命中时自动重建

## 适用场景

- 让 Claude Code/Cursor 查询类与方法签名而少读源文件
- 为 Unity、Spring Boot 等项目的 AI 辅助开发提供 API 索引
- 同时索引多个代码库供 agent 跨项目查询

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: **MCP server that indexes your codebase's public API at startup and serves it via compact tool responses, saving to
> L15: Parses source files, extracts public classes/methods/properties/fields/events, and serves them through 5 MCP tools.

## 星数曲线

```mermaid
xychart-beta
    title "fuatcankoseoglu/codesurface 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-30"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-27 21 → 2026-12-30 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `68415d870aeb` · [字段定义](../../DATASET.md)*
