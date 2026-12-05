# whitecircle/whitecircle-python

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/whitecircle/whitecircle-python) · [官网](https://whitecircle.com/sdk/python) · 组织维护

**White Circle 策略检查 API 的 Python SDK**

面向 White Circle API 的官方 Python 客户端：对消息、工具调用、agent 步骤和图像执行策略检查，并管理 Policy 与 Condition。提供同步与异步客户端、类型化响应、内联策略、批量检查（单次最多 50 个事件）、生成过程中的流式检查、Webhook 验签、按状态码分类的异常体系与重试逻辑。需 Python 3.11+，以 PyPI 包分发，配套 cookbook 与在线文档。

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

- 同步与异步客户端，类型化响应，支持内联策略随检查发送
- 流式检查：模型生成时逐段校验，仅放行通过的文本
- 批量检查单次最多 50 个事件，按发生顺序逐个判定
- 完整错误分类（400–5xx 各自异常子类）与重试策略说明

## 适用场景

- 为 LLM 应用接入策略检查，拦截未通过的消息与工具调用
- 在流式输出场景中只向用户展示通过检查的文本
- 以代码方式创建和管理 Policy、Condition 与指标
- 验证 Webhook 请求的签名与完整性

## 场景标签

 · 领域:AI 安全/LLM 基础设施

## 证据(README 行号)

> L5: Python client for the White Circle API: check messages, tool calls, agent steps
> L6: and images against your Policies, and manage Policies and Conditions. Sync and async clients, typed responses.
> L19: Requires Python 3.11+.

## 星数曲线

```mermaid
xychart-beta
    title "whitecircle/whitecircle-python 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-05"]
    y-axis "stars" 12 --> 16
    line [13, 15, 15]
```

2026-11-30 13 → 2026-12-05 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `23ecc24efa0a` · [字段定义](../../DATASET.md)*
