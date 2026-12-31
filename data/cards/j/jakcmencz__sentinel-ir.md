# jakcmencz/sentinel-ir

⭐ 34 · JavaScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/jakcmencz/sentinel-ir) · [官网](https://www.npmjs.com/package/sentinel-ir) · 个人维护

**把源码转为紧凑结构化 IR 供 LLM 推理的 tree-sitter 分析库**

sentinel-ir 将 JavaScript/TypeScript/TSX/Python/Rust 源文件解析为小型结构化 JSON：路由、导出、导入、环境变量读取、网络/文件系统/进程/加密调用、危险语法与风险等级，基于 tree-sitter AST 生成，供用户把 IR 而非原始源码发给 LLM。机制上压缩后约 500 字符量级，剔除注释与函数体以缩小 prompt 注入面；每个风险信号保留产生它的语法与行号；不支持的语言回落到文本模式检测。以 npm 包提供，附带 MCP server 与浏览器 playground。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将源码压缩为约 500 字符量级的结构化 IR，减少 token 消耗
- 剔除注释与字符串体，缩小 prompt 注入面
- 风险信号保留语法与行号（如 dynamic_code:eval@2）
- 提供 MCP server（sentinel-ir-mcp）与浏览器 playground

## 适用场景

- 把大文件的结构摘要发给 LLM 做代码审查
- AI agent 审核安装脚本是否有下载执行、反向 shell 等风险
- 按行号定位风险调用并核查 LLM 的结构性判断

## 场景标签

`代码审查` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L10: from the tree-sitter AST. You send that IR to
> L16: - MCP server for AI agents: `sentinel-ir-mcp`
> L102: Requires Node.js 20 or newer. The only dependency is `web-tree-sitter`:

## 星数曲线

```mermaid
xychart-beta
    title "jakcmencz/sentinel-ir 星数(近 8 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 18 --> 35
    line [19, 23, 25, 28, 29, 32, 34, 34]
```

2026-12-23 19 → 2026-12-31 34（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `9ee54c033f50` · [字段定义](../../DATASET.md)*
