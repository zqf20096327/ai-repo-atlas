# lzehrung/codegraph

⭐ 14 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lzehrung/codegraph) · [官网](https://lzehrung.github.io/codegraph/) · 个人维护

**给编码 agent 提供仓库结构地图的本地 CLI/TS 库/MCP 服务器**

基于 tree-sitter 的本地代码结构工具，读取仓库一次后构建文件、符号、引用与依赖的索引。提供 CLI 命令（符号查找、引用、调用者、依赖路径、影响分析、变更评审、图导出与本地查看器），同时以 TypeScript 库和 MCP 服务器形式提供，供编码 agent 查询结构信息而非逐文件夹探索。解析失败的引用以 partial/not_found 与原因码返回，标注覆盖范围限制。需 Node.js 22.16+ 或独立安装包。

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

- 构建文件/符号/引用/依赖的本地索引，支持 goto/refs/callers/deps 等查询
- MCP 服务器与 TypeScript 库形式供编码 agent 接入
- 引用返回 complete/partial/not_found 覆盖率与原因码
- 支持 JSON、Mermaid、DOT、SQLite 图导出与离线本地查看器

## 适用场景

- 让编码 agent 在改动前快速获取跨文件结构与依赖
- 评审本地或分支变更的风险信号与候选测试
- 分析改动影响范围与反向依赖
- 导出仓库依赖图并用本地 UI 浏览

## 场景标签

`编码 Agent` `知识图谱` · 领域:编码与开发

## 证据(README 行号)

> L14: Codegraph is a local CLI, TypeScript library, and MCP server for exploring code structure. It reads a repository on
> L16: Both people and coding agents use Codegraph. Without a map, an agent spends early steps listing folders, guessing s
> L55: For coding agents, see Agent setup to run `codegraph install`.

## 星数曲线

```mermaid
xychart-beta
    title "lzehrung/codegraph 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-16", "2026-12-26", "2027-01-01"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-12-03 11 → 2027-01-01 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c47cb4ec7ec6` · [字段定义](../../DATASET.md)*
