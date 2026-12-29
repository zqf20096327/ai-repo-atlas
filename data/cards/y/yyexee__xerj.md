# yyexee/xerj

⭐ 276 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/yyexee/xerj) · [官网](https://yyexee.github.io/xerj/) · 个人维护

**给 LLM agent 提供语义检索与 MCP 服务的工具**

xerj 定位为面向 agent 的 AI 搜索引擎与 MCP 服务器，打包为独立的 Rust 可执行文件，宣称无需外部运行时依赖。功能上支持本地与云端工具链通过 stdio 或 HTTP 传输并发发起检索查询，对来源段落排序并附结构化元数据，输出可作为推理循环的参考上下文。README 提供的快速开始命令为 git clone 后以 python -m xerj 建索引，与单二进制表述并列出现。支持自托管，提供 Telegram 群内的免费 beta 渠道，采用 MIT 许可。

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

- 面向 agent 的 MCP 端点，支持 stdio 与 HTTP 传输
- 并发检索查询并对来源段落排序、附结构化元数据
- 自托管运行，宣称无外部运行时依赖

## 适用场景

- 为自主运行的 LLM agent 提供联网检索上下文
- 自托管部署 MCP 搜索服务供本地/云端工具调用

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: **AI search engine and MCP server for agents — one Rust binary**
> L18: Packaged as a self-contained Rust executable, xerj unites semantic web retrieval with a native Model Context Protoc

## 星数曲线

```mermaid
xychart-beta
    title "yyexee/xerj 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 275 --> 279
    line [278, 276, 276]
```

2026-12-26 278 → 2026-12-29 276（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `b5a553b417f4` · [字段定义](../../DATASET.md)*
