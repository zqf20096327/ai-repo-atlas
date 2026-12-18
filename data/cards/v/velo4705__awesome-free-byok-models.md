# velo4705/awesome-free-byok-models

⭐ 110 · Python · CC0-1.0 · 推送 2026-12-17 · [GitHub](https://github.com/velo4705/awesome-free-byok-models) · 个人维护

**无需信用卡的免费 LLM API 服务商清单（BYOK 取用）**

以 awesome list 形式收录当前提供免费、可自动补充额度且注册无需信用卡的文本生成 LLM API 服务商，按可补充额度（每日/每周/每月）组织为约 42 家服务商条目。每家给出 OpenAI 兼容 Base URL、免费额度（RPM/TPD/TPM）、工具调用与错误处理支持状态、验证日期，以及按编码能力标注的模型表（上下文长度、用途、延迟）。数据来自服务商文档与 scripts/verify.py 的实测验证；范围排除图像生成、试用后付费、逆向访问等条目，并设有移除政策。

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

- 约 42 家免费可补充额度的 LLM API 服务商条目，含 Base URL 与额度数字
- 每家标注工具调用、Schema、错误处理支持与最近验证日期
- 经 scripts/verify.py 实测配额、上下文与延迟数据
- 明确的收录范围与移除政策

## 适用场景

- 为编码工具寻找无需信用卡的免费 LLM API 渠道
- 为个人项目或 AI 应用接入免费 API key 并按额度备选切换
- 查阅各服务商免费额度的速率限制与延迟参考数据

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L9: Text‑generation LLM API models that are currently available as free and self‑replenishing from their API providers, 
> L11: By using a **Bring Your Own Key (BYOK)** approach, you can plug your free API keys into **coding tools**, **custom 
> L19: **Scope:** Text-generation LLM API models with a *currently available, self-replenishing free tier* -- without requ

## 星数曲线

```mermaid
xychart-beta
    title "velo4705/awesome-free-byok-models 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 84 --> 112
    line [86, 87, 88, 91, 92, 95, 96, 98, 99, 100, 101, 104, 105, 106, 107, 109, 110]
```

2026-11-19 86 → 2026-12-18 110（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `cc1f0be7b192` · [字段定义](../../DATASET.md)*
