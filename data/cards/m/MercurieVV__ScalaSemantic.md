# MercurieVV/ScalaSemantic

⭐ 24 · Scala · MIT · 推送 2026-12-21 · [GitHub](https://github.com/MercurieVV/ScalaSemantic) · [官网](https://mercurievv.github.io/ScalaSemantic/) · 个人维护

**为 AI 编码代理提供 Scala 编译器级语义查询的 MCP server**

基于 SemanticDB 的 MCP server，向 AI 编码代理提供编译器已解析的 Scala 事实：精确符号与用法、类继承层次、隐式解析与调用路径，替代文本 grep 式检索。提供 30 余个 MCP 工具，覆盖查找、类型层级、隐式链、调用流、重构计划与会话管理；支持 Scala 2.13/3 与 sbt/Mill/Gradle 项目，兼容任意 MCP 客户端。仅需 Java 环境，一条 shell 脚本注册；可选 guard hook 限制代理对 .scala 文件使用 grep/Read。README 自述其 token 用量约为文本检索的十分之一量级（见基准章节引用）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从编译器生成的 SemanticDB 返回精确符号/类型/继承/隐式/调用路径
- 30+ 个 MCP 工具，含 find_usages、class_hierarchy、resolve_implicits、call_path 等
- 支持 Scala 2.13.* 与 3.*.*，适配 sbt/Mill/Gradle 项目
- 可选 guard hook 阻止代理对 .scala 文件执行 grep/cat/Read

## 适用场景

- 让 Claude Code 等代理做精确的 Scala 符号查找与引用定位
- 分析隐式解析与类型继承关系辅助 Scala 重构
- 减少代理浏览 Scala 代码时的无效文本匹配

## 场景标签

 · 领域:开发者工具/代码智能

## 证据(README 行号)

> L9: **ScalaSemantic** is an MCP server that gives AI coding agents compiler-resolved Scala facts — exact symbols, types,
> L11: Works with Scala 2.13.* and 3.*.*, any sbt/Mill/Gradle project, and any MCP-compatible agent (Claude Code, Codex, G

## 星数曲线

```mermaid
xychart-beta
    title "MercurieVV/ScalaSemantic 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-23"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-24 23 → 2026-12-23 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `28e8f7fb6250` · [字段定义](../../DATASET.md)*
