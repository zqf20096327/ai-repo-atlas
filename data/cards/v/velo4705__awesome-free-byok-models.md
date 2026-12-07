# velo4705/awesome-free-byok-models

⭐ 100 · Python · CC0-1.0 · 推送 2026-12-06 · [GitHub](https://github.com/velo4705/awesome-free-byok-models) · 个人维护

**给开发者整理无需信用卡的免费 BYOK LLM API 供应商清单**

Awesome 格式的策展清单，收录提供可持续补充免费额度、注册无需信用卡的文本生成 LLM API 供应商，覆盖 43 家 Replenishable 提供商。每个条目给出免费额度、上下文长度、延迟、工具调用能力、OpenAI 兼容 Base URL 与验证日期；数据来自供应商文档和 scripts/verify.py 的实测验证。范围明确排除图像生成、试用后付费、逆向工程接口等，并设有移除政策。面向开发者，用于接入编码工具或自建项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 收录 43 家免费额度可自动补充的 API 提供商
- 每家标注额度、上下文、延迟、工具调用支持与验证日期
- 通过 scripts/verify.py 做实时 API 验证与延迟测量
- 明确的收录范围与移除政策（付费墙/停服/强制验证即移除）

## 适用场景

- 为编码工具寻找无需绑卡的免费 LLM API
- 免费额度用尽时从清单中切换备用供应商
- 接入自建项目前核对各供应商配额与延迟

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L9: Text‑generation LLM API models that are currently available as free and self‑replenishing from their API providers, 
> L19: **Scope:** Text-generation LLM API models with a *currently available, self-replenishing free tier* -- without requ
> L23: **Data sources:** Quota, context size, and latency figures are drawn from provider documentation and live API verif

## 星数曲线

```mermaid
xychart-beta
    title "velo4705/awesome-free-byok-models 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 61 --> 103
    line [64, 80, 83, 84, 85, 86, 87, 88, 91, 92, 95, 96, 98, 99, 100, 100]
```

2026-11-07 64 → 2026-12-07 100（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `d9112e1c27f7` · [字段定义](../../DATASET.md)*
