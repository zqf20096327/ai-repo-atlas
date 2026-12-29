# whitecircle/whitecircle-python

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/whitecircle/whitecircle-python) · [官网](https://whitecircle.com/sdk/python) · 组织维护

**White Circle API 的官方 Python SDK：策略合规检查**

White Circle API 的官方 Python 客户端，同步与异步双客户端、类型化响应。可对消息、工具调用、agent 步骤和图像执行 Policy 检查，也支持通过代码管理 Policy 与 Condition。机制上提供：Inline Policy 随请求发送规则、单请求最多 50 条 Event 的批量检查、流式生成中逐段检查并只放行通过文本的 check_stream、webhook 签名校验，以及按异常类型分支的错误体系和受控重试（429/503 等）。需要 Python 3.11+ 与 dashboard 创建的 API key，按 eu/us 区域配置。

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

- 同步与异步客户端，类型化响应，支持流式检查 check_stream
- 批量检查：单请求最多 50 条 Event，按发生顺序逐条对照
- Inline Policy 可随检查请求直接携带规则
- webhook 原始体验签与按异常类型的错误分支体系

## 适用场景

- 对 LLM 应用的助手回复和工具调用做策略合规检查
- 流式输出场景下仅向用户展示通过检查的文本片段
- 在代码中管理 Policy、Condition 与指标配置
- 验证来自 White Circle 的 webhook 请求真实性

## 场景标签

 · 领域:LLM 基础设施/安全与合规

## 证据(README 行号)

> L5: Python client for the White Circle API: check messages, tool calls, agent steps

## 星数曲线

```mermaid
xychart-beta
    title "whitecircle/whitecircle-python 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-29"]
    y-axis "stars" 12 --> 16
    line [13, 15, 15]
```

2026-11-30 13 → 2026-12-29 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f2537b9d46e5` · [字段定义](../../DATASET.md)*
