# jakcmencz/sentinel-ir

⭐ 29 · JavaScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/jakcmencz/sentinel-ir) · [官网](https://www.npmjs.com/package/sentinel-ir) · 个人维护

**把源码压缩为可验证的结构化 IR 供 LLM 推理的 npm 库**

将 JavaScript/TypeScript/TSX/Python/Rust 源文件经 tree-sitter AST 解析为小型结构化 JSON（路由、导入导出、环境读取、网络/文件系统/进程/加密调用、风险信号及行号），供发送给 LLM 替代原始代码，降低 token 消耗与提示注入面。附 MCP server（sentinel-ir-mcp）与浏览器 Playground。IR 为有损表示，定位是分析文件而非让 LLM 重写代码；仅 Node.js 20+ 运行，唯一依赖 web-tree-sitter。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 tree-sitter AST 生成带行号的风险信号与事实清单
- 压缩 IR 约 500 字符起，示例中 96,821 字符源码压至 486 字符
- 注释与字符串体不入 IR，降低提示注入面
- 提供 MCP server 与免安装的浏览器 Playground

## 适用场景

- 让 AI agent 分析第三方脚本的安全性而不读原始代码
- 在发给 LLM 前减少 token 消耗与隐藏指令
- 审计依赖中的危险调用（进程派生、反序列化、环境外传）

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: Structural IR for AI reasoning over code.
> L10: from the tree-sitter AST. You send that IR to
> L92: The trade-off: the IR is lossy by design. It is meant for reasoning *about* a

## 星数曲线

```mermaid
xychart-beta
    title "jakcmencz/sentinel-ir 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 18 --> 30
    line [19, 23, 25, 28, 29]
```

2026-12-23 19 → 2026-12-27 29（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 low · 依据 README sha `cb004d081a26` · [字段定义](../../DATASET.md)*
