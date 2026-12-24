# filipw/AgentGuard

⭐ 26 · C# · MIT · 推送 2026-12-18 · [GitHub](https://github.com/filipw/AgentGuard) · [官网](https://filipw.github.io/AgentGuard/) · 个人维护

**为 .NET AI Agent 提供声明式安全护栏与合规控制**

一个 .NET 类库（NuGet 分发，MIT 许可），以可组合、可测试的声明式规则为 AI Agent 提供输入/输出护栏。核心引擎框架无关，可通过适配器接入 Microsoft Agent Framework、Semantic Kernel 等中间件管线。规则分多层：离线正则规则（输入归一化、提示注入检测、PII 脱敏、密钥检测、Token 预算）、ONNX 本地模型规则（Defender 注入分类、GLiNER NER）、远程 HTTP 分类器、以及基于 IChatClient 的 LLM-as-judge 规则（主题边界、有据性检查、版权检测等）。RAG 检索过滤与工具调用/结果护栏也内置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 正则/ONNX/远程分类/LLM-as-judge 四层可组合规则体系
- 离线 PII 检测脱敏引擎，含多国实体包与可逆去标识化
- RAG 检索片段过滤与工具调用参数/结果的注入检测
- 默认离线可用，无需配置即可使用默认规则

## 适用场景

- 上线前给 .NET AI Agent 加提示注入与越狱拦截
- 对话系统中检测并脱敏 PII 与 API 密钥
- 过滤 RAG 知识库内容中的间接注入与敏感信息
- 对 Agent 响应做主题边界与版权合规检查

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **Declarative guardrails and safety controls for .NET AI agents**
> L9: What NeMo Guardrails and Guardrails AI do for Python, **AgentGuard** does for .NET - with the fluent APIs, composabl
> L15: The core engine is **framework-agnostic** - use it standalone, with Microsoft Agent Framework, Semantic Kernel, or 

## 星数曲线

```mermaid
xychart-beta
    title "filipw/AgentGuard 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-25 26 → 2026-12-24 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `72d6c8c40d60` · [字段定义](../../DATASET.md)*
