# sneex-seo/claude-code-seo-agent

⭐ 3 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/sneex-seo/claude-code-seo-agent) · [官网](https://oleksiimatuznyi.com/lab/seo-agent/) · 个人维护

**面向 SEO 从业者的 Claude Code 语义审计 Agent（13 项技能）**

这是一套运行于 Claude Code 之上的 SEO 自动化项目，以 13 项技能组织，覆盖语义聚类、Google 排名检查、元标签撰写、技术审计、GSC 快速优化与 AI Overview 监控。项目定位为虚拟初级/中级 SEO 专员，在对话中下达指令即可产出成果。所有数据仅来自 API（Serpstat、DataForSEO）或用户导出，不支持凭空生成，算术运算由 Python 脚本而非大模型完成。核心限制：依赖多个付费 API 密钥，且需具备 Claude Pro 订阅或 Anthropic API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 项技能覆盖关键词聚类、排名校验、元标签、内容简报、技术审计与 AI Overview 监控
- 所有数值（频率、排名、流量）仅来自 API 或用户导出，不支持凭空编造
- Python 脚本负责算术计算与语义覆盖统计，由模型完成规则判断与流程编排
- 每项技能配有验收前的逐步清单，修正反馈自动写入 lessons.md

## 适用场景

- 为乌克兰 Google 市场构建语义核心，并自动组织为多层级页面结构
- 用 GSC 数据获取快速可执行的排名优化建议
- 通过 Serpstat/ChatGPT 交叉验证关键词聚类质量
- 监控 AI Overview 的出现频率与内容覆盖情况

## 场景标签

 · 领域:数字营销/SEO 自动化

## 证据(README 行号)

> L3: Віртуальний SEO-спеціаліст рівня джун/мідл для Claude Code. Відкриваєте папку в Claude Code і ставите задачі в чаті,
> L5: Це не окрема програма, а набір інструкцій і скриптів для Claude Code:
> L8: - `scripts/` - розрахунки, які не можна довіряти моделі «на око»: API Serpstat і DataForSEO, структура конкурентів, 

## 星数曲线

```mermaid
xychart-beta
    title "sneex-seo/claude-code-seo-agent 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9d37cdff02df` · [字段定义](../../DATASET.md)*
