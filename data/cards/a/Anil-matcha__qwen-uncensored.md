# Anil-matcha/qwen-uncensored

⭐ 3 · MIT · 推送 2026-11-25 · [GitHub](https://github.com/Anil-matcha/qwen-uncensored) · [官网](https://muapi.ai/qwen-abliterated-api) · 个人维护

**Muapi 托管 Qwen 去审查模型 API 路由的调用指南**

该仓库是一份文档型指南，比较 Muapi 托管的六条 Qwen 系列路由（Qwen 3.8 Abliterated/Obliterated、Qwen 2.5 及三条 Qwen 3.5 Derestricted 变体），列出各路由的模型 ID、上下文长度、输入类型、每百万 token 价格与输出上限，并提供 curl 与 Python 示例演示提交 prompt、轮询 request_id 获取结果及流式输出。仓库本身不分发模型权重，也不独立验证模型行为，价格与可用性以 Muapi 实时页面为准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对比六条 Muapi 托管 Qwen 路由的上下文、价格与输出上限
- 提供 curl 与 Python 示例：提交 prompt、轮询结果、流式输出
- 说明 abliterated/obliterated/derestricted 标签的含义与限制
- 附模型选择、请求 schema、错误处理、FAQ 等文档索引

## 适用场景

- 在 Muapi 上选择合适的 Qwen 去审查模型路由
- 按示例快速调用托管 API 并获取生成结果
- 对比各路由定价与输入输出限制以做预算评估

## 场景标签

 · 领域:LLM 基础设施/API 文档

## 证据(README 行号)

> L1: # Qwen Abliterated API with Muapi
> L3: Compare six Muapi-hosted Qwen routes: Qwen 3.8 Abliterated and Obliterated, Qwen 2.5, and three Qwen 3.5 Derestricte
> L68: This repository documents hosted Muapi routes. It does not distribute model weights or independently verify model b

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/qwen-uncensored 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f5557a26c24c` · [字段定义](../../DATASET.md)*
