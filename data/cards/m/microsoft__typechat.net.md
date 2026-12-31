# microsoft/typechat.net

⭐ 233 · C# · MIT · 推送 2026-12-29 · [GitHub](https://github.com/microsoft/typechat.net) · 组织维护

**帮助 .NET 开发者用强类型构建语言模型自然语言接口的库**

TypeChat.NET 是跨平台 .NET 库集合，将语言模型输出翻译为符合 schema 的强类型 JSON 对象并做校验，校验错误回传模型进行修复；包含 JSON 翻译、程序合成（Plans/JSON DSL）与 Semantic Kernel 集成三个程序集。支持多模态提示（图文混合）、OpenAI Chat Completions 与 Responses API、Typescript schema 导出、词汇表约束与失败结果诊断信息。状态为活跃开发中，文档随代码演进。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- JSON 翻译、校验、修复与反序列化流程，校验错误回传模型修复
- 将自然语言请求合成为带语法的 JSON 程序（Plans），可解释运行或编译为 .NET 代码
- 多模态提示支持图片与文本一起发送给视觉模型
- OpenAI Responses API 自动选择与 Azure v1 路由支持

## 适用场景

- 在 .NET 应用中把用户自然语言意图转为强类型对象
- 用 JSON 程序/Plan 表示并执行自然语言表达的操作序列
- 结合 Semantic Kernel 在现有 .NET 项目中接入模型能力

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: TypeChat.NET brings the ideas of TypeChat to .NET.
> L7: TypeChat.NET provides **cross platform** libraries that help you build natural language interfaces with language mod
> L29: TypeChat uses language models to translate user intent into JSON that conforms to a schema. This JSON is then valid

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/typechat.net 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 228 --> 234
    line [229, 232, 233, 233]
```

2026-12-02 229 → 2026-12-31 233（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b457e49407cb` · [字段定义](../../DATASET.md)*
