# Faultline-lab/faultgate-zero

⭐ 3 · Python · MIT · 推送 2026-10-30 · [GitHub](https://github.com/Faultline-lab/faultgate-zero) · [官网](https://www.faultline-labs.com/products/faultgate-zero/) · 个人维护

**给开发者的 pytest 插件：捕获 agent 工具调用类故障**

以 pytest 插件形式安装，运行 pytest 时包装 OpenAI、Anthropic、LiteLLM 等 SDK 方法，在内存中记录测试期间每次模型调用与工具调用，测试结束时检查：空结果循环、重复相同调用、被忽略的工具错误、被后备消息掩盖的 provider 错误、token 截断回答、违反策略文件的工具调用。无需 LLM judge、无网络、无账号；运行时依赖仅 pytest。支持策略文件、CLI/pyproject/环境变量配置、JSON/Markdown/OTLP 报告，以及第三方检查插件扩展。0.2.0 alpha 状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 7 类内置检查：search_loop、repeated_call、unrecovered_tool_error、unrecovered_model_error、context_overflow、policy、abstention
- 包装 SDK 但不改变其返回值，插件自身缺陷不破坏测试运行
- 策略文件支持 allow/deny_patterns/参数上限/身份参数/前置工具等规则
- 支持 pytest-xdist 合并报告与 OTLP/JSON 导出

## 适用场景

- 为驱动 agent 的 pytest 测试补充回答之外的故障断言
- 用 policy.json 约束退款额度、身份校验、必经步骤等业务策略
- 在 CI 中用 GitHub Step Summary 输出失败运行的 Markdown 报告

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Agent failure checks that run inside your existing pytest tests. No tracing setup, no collector, no
> L46: While tests run, faultgate-zero wraps the model SDK methods (OpenAI, Anthropic, LiteLLM). Each test is

## 星数曲线

```mermaid
xychart-beta
    title "Faultline-lab/faultgate-zero 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2456fbf472df` · [字段定义](../../DATASET.md)*
