# velo4705/awesome-free-byok-models

⭐ 115 · Python · CC0-1.0 · 推送 2027-01-01 · [GitHub](https://github.com/velo4705/awesome-free-byok-models) · 个人维护

**给开发者整理无需信用卡的免费 BYOK LLM API 清单**

一个 Awesome 清单，收录当前提供免费且自动补充额度的文本生成 LLM API 服务。收录标准：注册无需信用卡/账单信息、额度自动重置、可通过 OpenAI 兼容或原生端点标准 API 调用；排除图像生成、试用期后收费、需逆向访问的服务。每个供应商条目列出免费额度、Base URL、验证日期、免费模型清单（含上下文大小与延迟），数据来自供应商文档及 scripts/verify.py 实测，并声明免费额度变动时的移除政策。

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

- 按免费额度、上下文、延迟实测整理供应商推荐表
- 每个供应商标注验证日期、免费额度与 OpenAI 兼容 Base URL
- 明确的收录范围与移除政策，免费额度失效即移除
- 附 scripts/verify.py 用于配额与延迟的实机核验

## 适用场景

- 为编程工具或自建项目寻找免信用卡的免费 LLM API
- 免费额度触发限流时切换备用供应商
- 对比各供应商免费层的配额、上下文长度与延迟

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L9: Text‑generation LLM API models that are currently available as free and self‑replenishing from their API providers, 
> L19: **Scope:** Text-generation LLM API models with a *currently available, self-replenishing free tier* -- without requ
> L31: Providers offering the strongest verified free tiers across different trade-offs, tabulated based on quota, context

## 星数曲线

```mermaid
xychart-beta
    title "velo4705/awesome-free-byok-models 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 97 --> 115
    line [98, 99, 100, 101, 104, 105, 106, 107, 109, 110, 111, 113, 114, 114]
```

2026-12-04 98 → 2027-01-02 114（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `922c31a7c3af` · [字段定义](../../DATASET.md)*
