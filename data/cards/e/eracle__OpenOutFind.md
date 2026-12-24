# eracle/OpenOutFind

⭐ 61 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/eracle/OpenOutFind) · [官网](https://openoutreach.app) · 个人维护

**自托管 CLI：用 AI 从授权数据源找并筛选 B2B 销售线索**

自托管的开源命令行工具：用户输入产品描述与目标市场，工具调用 LLM 生成多组搜索式，从授权数据源（BetterContact Lead Finder）分页检索匹配的公司画像，再由 LLM 逐一对照 ICP 判定是否合适，并以自然语言写出每条入选理由。主动学习模块（画像嵌入上的高斯过程）根据判定结果挑选下一批待评估者，README 明确说明该学习环路尚属实验性质。运行结束输出 CSV/JSON Lines，列名兼容 Instantly、Smartlead 等群发工具的导入格式；本工具不发邮件，发送由外部工具完成。需要 LLM API key 与 BetterContact key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 对每条线索给出可读的入选理由（reason 列）
- 高斯过程主动学习环路挑选待评估候选（自述为实验性）
- CSV 列名兼容 Instantly/Smartlead 导入，无需列映射
- 无浏览器、无社交账号、无爬虫的检索方式

## 适用场景

- 为冷邮件campaign生成带理由的潜在客户名单
- 把导出的 CSV 直接导入现有群发工具
- 自托管方式管理线索筛选流程并自带供应商 key

## 场景标签

 · 领域:销售/营销自动化

## 证据(README 行号)

> L20: OpenOutFind is a **self-hosted, open-source lead finder that qualifies for you**. You describe your product and you
> L39: 4. **An LLM qualifies each candidate** against your ICP and **writes down why**. A model of your ICP (Gaussian Proc
> L130: |1|**An LLM API key**|OpenAI, Anthropic, or any OpenAI-compatible endpoint|

## 星数曲线

```mermaid
xychart-beta
    title "eracle/OpenOutFind 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 48 --> 62
    line [49, 50, 51, 53, 54, 55, 57, 58, 59, 60, 61, 61]
```

2026-11-25 49 → 2026-12-24 61（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7f5899b1e2fb` · [字段定义](../../DATASET.md)*
