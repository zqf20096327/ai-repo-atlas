# modelgo/dsh-modelgo-provider

⭐ 787 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/modelgo/dsh-modelgo-provider) · [官网](https://modelgo.ai/?utm_source=dsh-market&utm_medium=sponsorship&utm_content=market_first_plugin&campaign_id=dsh-market&ad_group_id=market_first_plugin) · 组织维护 · 中文 README

**为 DeepSeek Harness 接入 ModelGo 模型的插件**

该插件在 DeepSeek Harness（dsh）的模型选择器中新增 ModelGo 模型分组：安装后粘贴 mgk_ 开头的 API key 即可在会话中选用模型，无需重启。提供按厂商分组的模型开关/搜索/过滤/重命名、自检诊断（版本、网络、密钥、协议，不调用模型）、会话内图像生成（默认关闭、按张计费）、基于公开价目表的单轮与累计成本估算、含时延与失败率的用量仪表盘（本地 JSONL 记录，保留 90 天/5 万条，不含对话文本与密钥），以及峰时提示与更低价模型切换。要求 DSH 0.2.1–0.3.x。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 DSH 模型选择器中加入 ModelGo 分组，粘贴 key 即用，无需重启
- 自检页检查版本、网络、key、模型列表与协议且不产生调用费用
- 本地记录调用量、估算成本与时延指标，密钥存于 DSH 凭据存储
- 峰时提示当前倍率并给出输入输出均更便宜的候选模型

## 适用场景

- 在 DSH 会话中通过一个 key 使用 ModelGo 的多个模型
- 跟踪每个会话/项目/模型的调用成本与耗时
- 在峰时找到当下输入输出单价更低的替代模型

## 场景标签

`模型网关` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L13: ModelGo model provider for DeepSeek Harness (dsh): adds ModelGo models to the DSH model picker. Install it, paste a
> L62: |**Use ModelGo models in DSH**|Adds a ModelGo group to the model picker, with the chat models your key may use.|

## 星数曲线

```mermaid
xychart-beta
    title "modelgo/dsh-modelgo-provider 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 865
    line [5, 425, 616, 754, 787]
```

2026-12-18 5 → 2026-12-23 787（+782）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e39f53123819` · [字段定义](../../DATASET.md)*
