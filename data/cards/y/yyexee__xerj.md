# yyexee/xerj

⭐ 276 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/yyexee/xerj) · [官网](https://yyexee.github.io/xerj/) · 个人维护

**给 agent 用的 AI 搜索引擎与 MCP 服务器，单二进制**

自称是面向 agent 的 AI 搜索引擎与 MCP 服务器，以单个 Rust 二进制形式提供，无外部服务。功能包括索引本地代码、合同、文档与日志，提供 MCP server 供 agent 直接查询，搜索结果带严格引用（strict citations）。README 给出 git clone 加 python -m 的快速开始流程，并声明可在本地自托管运行；free beta 通过 Telegram 群获取。README 标题自称 'trending project' 的改编版本，自述内容与快速开始中出现的 python 调用方式存在不一致。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 索引本地代码、合同、文档与日志
- 提供 MCP server 供 agent 直接查询
- 搜索结果带严格引用
- 单 Rust 二进制，无外部服务，支持自托管

## 适用场景

- 让本地 agent 通过 MCP 查询已索引的代码与文档
- 对本地合同、日志等文件建立可检索索引并要求引用出处

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: **AI search engine and MCP server for agents — one Rust binary**
> L21: - MCP server so agents can query it directly

## 星数曲线

```mermaid
xychart-beta
    title "yyexee/xerj 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 275 --> 279
    line [278, 276]
```

2026-12-26 278 → 2026-12-27 276（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `8884842dd130` · [字段定义](../../DATASET.md)*
