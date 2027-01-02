# mnfst/llm-shutdowns

⭐ 12 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mnfst/llm-shutdowns) · [官网](https://manifest.build/models/) · 组织维护

**追踪各服务商即将停用的 LLM 模型清单及替代建议**

该项目每日从各模型服务商官方页面抓取更新，汇总即将停用的模型清单：包含停用日期、模型 ID、所属服务商、失效或重定向事件，以及可替代模型建议。数据以 README 表格和 open-data 形式发布，并附带 CodeQL、测试覆盖率等质量检查标识。使用者可通过网页查看未来 30 天内的停用计划；仓库本身不提供安装或运行组件，核心交付物是持续维护的停用数据集。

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

- 每日从服务商官方页面更新停用数据
- 表格记录停用日期、模型 ID、服务商、事件类型（fails/redirected）与替代模型
- 覆盖 OpenAI、Anthropic、Mistral、Together AI、DeepInfra、OpenRouter 等多家服务商
- 以 open-data 开放数据形式发布

## 适用场景

- 检查我调用的模型 ID 是否即将停用
- 在模型下线前提前找到替代模型
- 监控多家服务商的模型生命周期变化

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7:  Every AI model about to stop working, the day it stops, and what to use instead.
> L9:  Updated every day from the providers' own pages.
> L15: ## Shutdowns in the next 30 days

## 星数曲线

```mermaid
xychart-beta
    title "mnfst/llm-shutdowns 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2027-01-01 12 → 2027-01-02 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `66765540e677` · [字段定义](../../DATASET.md)*
