# Tejas164321/FinPal

⭐ 16 · TypeScript · 推送 2026-12-01 · [GitHub](https://github.com/Tejas164321/FinPal) · [官网](https://finpal.tejasfolio.in) · 个人维护

**面向 UPI 用户的 AI 个人财务管理仪表盘**

解析 GPay、PhonePe 与银行对账单（CSV/PDF/Excel），自动分类交易、跟踪预算并提供投资模拟（SIP/FD 复利计算）。分类采用混合机制：先走规则，未匹配项才调用 Google Gemini，降低 AI 使用量。前端 React 18 + Vite + Tailwind，后端 Express 处理文件解析。README 中多数页面标注为 Placeholder，Dashboard 与首页为 Ready 状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 上传对账单自动分类交易（CSV/PDF/Excel）
- 规则优先、Gemini 兜底的混合分类机制
- 预算管理与 SIP/FD 投资模拟计算
- 移动端优先的暗色主题仪表盘

## 适用场景

- 把 GPay/PhonePe 账单导入后查看消费分类与趋势
- 设置支出限额并跟踪预算进度
- 用 SIP/FD 计算器模拟投资回报

## 场景标签

 · 领域:个人理财/金融科技

## 证据(README 行号)

> L16: FinPal turns raw UPI transaction history into clear financial insight. Upload statements from GPay, PhonePe, or you
> L23: |**Hybrid Categorization**|Rule-based classification first, with Google Gemini as the AI fallback|
> L52: 3. Each transaction is categorized by rules first. Only unmatched ones go to Gemini, which keeps AI usage low.

## 星数曲线

```mermaid
xychart-beta
    title "Tejas164321/FinPal 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2026-12-31 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `39d33691c06d` · [字段定义](../../DATASET.md)*
