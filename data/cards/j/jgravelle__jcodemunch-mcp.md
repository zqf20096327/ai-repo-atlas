# jgravelle/jcodemunch-mcp

⭐ 2,928 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/jgravelle/jcodemunch-mcp) · [官网](https://jcodemunch.com/) · 个人维护

**面向 AI 编码代理的符号级代码检索 MCP 服务器**

以 tree-sitter AST 解析代码库，一次性建立本地符号索引（签名、类型、限定名、摘要、字节偏移），供 MCP 客户端按符号而非整文件取回源码。提供 search_symbols、get_symbol_source、get_call_hierarchy、get_blast_radius、assemble_task_context 等工具，README 附带 token 消耗基准与复现方法。本地运行，无需 API key；通过 uv tool 安装，init 为各客户端写入配置；个人使用免费，商业使用需购买许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- tree-sitter 解析的符号级索引，按字节精度取回单个函数/类
- get_blast_radius 与 find_importers 等结构性查询
- 默认六工具前门，jcodemunch-mcp surface 查看对外工具集
- starter packs 提供未克隆框架的符号索引（免费包无需许可）

## 适用场景

- 让编码代理只取需要的函数源码以节省上下文窗口
- 改动前查询某符号的受影响文件与符号范围
- 查看未克隆框架的签名与导入关系

## 场景标签

 · 领域:开发者工具/AI 编码基础设施

## 证据(README 行号)

> L3: **An MCP server that retrieves source code by symbol, not by file, using tree-sitter AST parsing.** It uses 96.3% fe
> L30: **jCodeMunch indexes a codebase once and lets agents retrieve only the exact code they need**: functions, classes, 

## 星数曲线

```mermaid
xychart-beta
    title "jgravelle/jcodemunch-mcp 星数(近 21 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2869 --> 2933
    line [2874, 2877, 2875, 2874, 2889, 2897, 2898, 2901, 2900, 2899, 2900, 2901, 2902, 2904, 2910, 2913, 2916, 2920, 2922, 2925, 2928]
```

2026-11-28 2,874 → 2026-12-27 2,928（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `86a3d6d0b647` · [字段定义](../../DATASET.md)*
