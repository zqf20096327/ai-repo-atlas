# velo4705/awesome-free-byok-models

⭐ 111 · Python · CC0-1.0 · 推送 2026-12-20 · [GitHub](https://github.com/velo4705/awesome-free-byok-models) · 个人维护

**为开发者整理无需信用卡的免费 LLM API 清单**

一份 awesome 形式的文本生成 LLM API 免费额度清单，按 BYOK（自带密钥）方式供开发者在编码工具、自建项目或 AI 应用中接入。收录标准：注册无需账单信息、配额自动补充、可通过标准 API（OpenAI 兼容或厂商原生）访问；排除图像生成、试用后收费、逆向接入等服务。每个条目记录配额、上下文长度、延迟、工具调用支持与验证日期，数据由 scripts/verify.py 通过文档与实机 API 核验，并声明免费档变动时的移除政策。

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

- 收录 42 个提供自动补充免费档的 API 供应商
- 每条目含配额、上下文、延迟、工具调用与验证日期
- 以 scripts/verify.py 进行实机 API 验证
- 明确收录范围与移除政策

## 适用场景

- 为编码工具接入一个无需绑卡的免费 LLM API
- 免费额度用尽时在本清单中找备用供应商
- 比较各供应商免费档的配额、上下文与延迟

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L9: Text‑generation LLM API models that are currently available as free and self‑replenishing from their API providers, 
> L19: **Scope:** Text-generation LLM API models with a *currently available, self-replenishing free tier* -- without requ
> L23: **Data sources:** Quota, context size, and latency figures are drawn from provider documentation and live API verif

## 星数曲线

```mermaid
xychart-beta
    title "velo4705/awesome-free-byok-models 星数(近 18 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 85 --> 113
    line [87, 88, 91, 92, 95, 96, 98, 99, 100, 101, 104, 105, 106, 107, 109, 110, 111, 111]
```

2026-11-22 87 → 2026-12-21 111（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `dc1487bbee35` · [字段定义](../../DATASET.md)*
