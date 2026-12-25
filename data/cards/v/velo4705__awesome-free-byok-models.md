# velo4705/awesome-free-byok-models

⭐ 111 · Python · CC0-1.0 · 推送 2026-12-24 · [GitHub](https://github.com/velo4705/awesome-free-byok-models) · 个人维护

**给开发者整理免信用卡可用的 BYOK 免费 LLM API 清单**

以 awesome 清单形式收录带自续免费额度的文本生成 LLM API 提供商，按配额、上下文长度、延迟表格化整理每个提供商的免费模型、Base URL 与验证日期。收录标准要求注册无需账单信息、额度自动重置、端点可通过标准 API（OpenAI 兼容或提供商原生格式）调用，排除图像生成、试用后付费及逆向访问渠道。清单配有移除政策，并声明数据来自提供商文档与 scripts/verify.py 的 API 实测验证。面向开发者接入编码工具、自建项目或 AI 应用。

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

- 按配额、上下文、延迟表格化 39 个自续免费额度的提供商
- 每个提供商标注免费模型、Base URL 与最近验证日期
- 通过 scripts/verify.py 做实时 API 验证与延迟测量
- 明确的收录范围（Scope）与移除政策

## 适用场景

- 为编码工具或自建项目找免信用卡的免费 LLM API
- 某提供商限流时切换到清单中的备用提供商
- 接入前核对各免费额度的配额与上下文大小

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L9: Text‑generation LLM API models that are currently available as free and self‑replenishing from their API providers, 
> L19: **Scope:** Text-generation LLM API models with a *currently available, self-replenishing free tier* -- without requ
> L31: Providers offering the strongest verified free tiers across different trade-offs, tabulated based on quota, context

## 星数曲线

```mermaid
xychart-beta
    title "velo4705/awesome-free-byok-models 星数(近 15 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-25"]
    y-axis "stars" 91 --> 112
    line [92, 95, 96, 98, 99, 100, 101, 104, 105, 106, 107, 109, 110, 111, 111]
```

2026-11-26 92 → 2026-12-25 111（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `769f6bd898ab` · [字段定义](../../DATASET.md)*
