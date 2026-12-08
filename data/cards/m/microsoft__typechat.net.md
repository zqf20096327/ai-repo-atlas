# microsoft/typechat.net

⭐ 229 · C# · MIT · 推送 2026-11-30 · [GitHub](https://github.com/microsoft/typechat.net) · 组织维护

**.NET 开发者用强类型与验证构建自然语言接口的库**

TypeChat.NET 将 TypeChat 理念移植到 .NET，由三个程序集组成：Microsoft.TypeChat 用语言模型把用户意图翻译成符合 schema 的 JSON 并验证、修复、反序列化为强类型对象；Microsoft.TypeChat.Program 把自然语言合成为带文法的 JSON 程序（Plans），可用解释器运行或经 DLR 编译成 .NET 代码；Microsoft.TypeChat.SemanticKernel 提供 Semantic Kernel 集成。需 OpenAI 模型，已测试 gpt-35-turbo/gpt-4/ada-002。处于活跃开发期，官方包为 preview 版本，构建需 .NET SDK 8 及以上。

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

- JSON 翻译、验证、修复与反序列化的完整管线
- JSON 程序/Plan 的合成、类型检查、解释执行与编译
- 多模态提示：文本伴随图片输入给视觉模型
- Semantic Kernel 集成与 OpenAI Responses API 支持

## 适用场景

- 把用户自然语言请求转成可执行的强类型动作对象
- 为 .NET 应用生成可校验的 JSON 计划/DSL 程序
- 基于 schema 词汇表约束模型输出的取值范围

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: TypeChat.NET provides **cross platform** libraries that help you build natural language interfaces with language mod
> L29: TypeChat uses language models to translate user intent into JSON that conforms to a schema. This JSON is then valid
> L173: Use a serviced .NET SDK 8 or newer, including when building from Visual Studio.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/typechat.net 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-30", "2026-12-08"]
    y-axis "stars" 228 --> 231
    line [230, 229, 229]
```

2026-11-08 230 → 2026-12-08 229（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `802df27a6a93` · [字段定义](../../DATASET.md)*
