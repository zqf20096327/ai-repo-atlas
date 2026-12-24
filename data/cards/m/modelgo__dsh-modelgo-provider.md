# modelgo/dsh-modelgo-provider

⭐ 787 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/modelgo/dsh-modelgo-provider) · [官网](https://modelgo.ai/?utm_source=dsh-market&utm_medium=sponsorship&utm_content=market_first_plugin&campaign_id=dsh-market&ad_group_id=market_first_plugin) · 组织维护

**为 DSH 接入 ModelGo 模型的插件：一个 key 添加多个聊天模型**

DeepSeek Harness (DSH) 的模型提供方插件，将 ModelGo 模型加入 DSH 模型选择器：安装后粘贴 API key 即可在对话中选用。插件支持模型分组开关、按用途（编码/日常/长文档/低成本/图像）推荐、逐轮与按日的用量与成本估算、对话内图像生成、自检诊断。密钥保存在 DSH 凭据存储；成本为按官方目录价格的估算值。要求 DSH 0.2.1–0.4.x，不支持 0.5.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一个 key 将 ModelGo 的 100+ 模型加入 DSH 模型选择器
- 按用途给出 Top score/Balanced/Budget 三档模型推荐
- 逐轮成本估算：按目录价格缓存 6 小时，含峰值时段与分段计价规则
- Self-check 自检 DSH 版本、网络、key、模型列表与协议

## 适用场景

- 在 DSH 对话中用一个 key 选用多家厂商模型
- 按编码/日常问答等用途挑选合适模型
- 跟踪每次调用的估算费用与按日用量统计

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L18: ModelGo model provider for DeepSeek Harness (dsh): adds ModelGo models to the DSH model picker. Install it, paste a
> L67: |**Use ModelGo models in DSH**|Adds a ModelGo group to the model picker, with the chat models your key may use.|

## 星数曲线

```mermaid
xychart-beta
    title "modelgo/dsh-modelgo-provider 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 865
    line [5, 425, 616, 754, 787, 787]
```

2026-12-18 5 → 2026-12-24 787（+782）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `41ec8288daf8` · [字段定义](../../DATASET.md)*
