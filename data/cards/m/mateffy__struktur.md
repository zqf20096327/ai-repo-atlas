# mateffy/struktur

⭐ 16 · JavaScript · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/mateffy/struktur) · [官网](https://struktur.sh) · 个人维护

**面向开发者的 LLM 结构化数据提取工具：文档进、JSON 出**

一个 CLI 与 SDK 形式的结构化数据提取工具：输入 PDF、文本、HTML、图片等文件，按用户定义的 schema（JSON Schema 或 fields 简写）输出经过校验的 JSON。内部将文件解析为 Artifact JSON，默认由沙箱化 Agent 自主探索文档（read/grep/glob），每次模型输出都做 schema 校验，失败自动重试；大文档提供 simple/parallel/sequential/doublePass 等分块与合并策略。支持环境变量或内置凭据管理器配置多家 LLM API key，npm 全局安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 默认策略：在同一进程内沙箱运行，仅用模拟 shell（read/grep/glob）探索文档
- 每次 LLM 输出自动按 schema 校验，失败将错误回传模型重试
- 内置解析层支持 PDF/文本/Markdown/HTML/图片，可注册 npm 包或命令行自定义解析器
- 支持上下文预填充（prefill）与图片查看上限控制

## 适用场景

- 从发票、合同等 PDF 中按字段提取结构化数据
- 对长文档分块提取数组字段并去重合并
- 在数据管道中用 parse 命令缓存解析后的 Artifact JSON

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7:  All-in-one tool for structured data extraction using LLMs. Feed it documents, get back validated JSON. Handles pars
> L117: Struktur converts input files into **Artifacts** — normalized JSON with text and media slices. The **Agent** then 

## 星数曲线

```mermaid
xychart-beta
    title "mateffy/struktur 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-30 16 → 2026-12-29 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9b6ff2466c87` · [字段定义](../../DATASET.md)*
