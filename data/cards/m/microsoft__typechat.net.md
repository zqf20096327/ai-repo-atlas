# microsoft/typechat.net

⭐ 233 · C# · MIT · 推送 2027-01-01 · [GitHub](https://github.com/microsoft/typechat.net) · 组织维护

**为 .NET 开发者提供的自然语言接口构建库**

TypeChat.NET 将 TypeChat 的思路移植到 .NET，提供跨平台类库：用语言模型把用户意图翻译成符合 schema 的强类型 JSON 对象，随后进行验证与反序列化，验证错误会回传给模型触发修复（repair）；另含 JSON 程序（Plans）的合成、类型检查、解释执行与编译为 .NET 代码。以 NuGet 包分发，由多个程序集组成，包含 Microsoft.TypeChat、TypeChat.Program 及 Semantic Kernel 集成库，支持多模态提示、词表约束、Typescript schema 导出与失败结果元数据访问。README 声明项目处于活跃开发阶段，仅测试过 Typescript schema。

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

- JSON 翻译、验证、修复与反序列化的完整流程
- 自然语言到 JSON 程序（Plans）的合成与解释运行
- 多模态提示支持，图像可与文本一同发送给视觉模型
- 与 Microsoft Semantic Kernel 的集成程序集

## 适用场景

- 在 .NET 应用中把自然语言请求转成强类型业务对象
- 构建带类型校验的对话式命令界面
- 把自然语言请求编译为可执行的 JSON 计划程序

## 场景标签

`Agent 框架` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L7: TypeChat.NET provides **cross platform** libraries that help you build natural language interfaces with language mod
> L29: TypeChat uses language models to translate user intent into JSON that conforms to a schema. This JSON is then valid

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/typechat.net 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 228 --> 234
    line [229, 232, 233, 233]
```

2026-12-04 229 → 2027-01-02 233（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2ddf0943f7e2` · [字段定义](../../DATASET.md)*
