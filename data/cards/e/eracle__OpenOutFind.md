# eracle/OpenOutFind

⭐ 51 · Python · Apache-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/eracle/OpenOutFind) · [官网](https://openoutreach.app) · 个人维护

**自托管 AI Agent CLI：按产品描述生成并筛选匹配的 B2B 潜在客户**

自托管的开源潜在客户查找 CLI：用户输入产品描述与目标市场，LLM 生成多组检索查询，从持牌数据源（BetterContact Lead Finder）翻页发现候选人；每个候选由 LLM 按 ICP 判定并用自然语言写出入选理由，再以 CSV/JSON Lines 输出，字段与 Instantly/Smartlead 等群发工具的导入格式对齐。付费邮箱查询按置信度门控、按验证命中计费。不发送邮件、无浏览器与账号，依赖 LLM key 与 BetterContact key 两个环境变量；学习循环为自述的实验性功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LLM 资格判定并为每个 lead 写出文字理由（reason 列）
- best-first 多轮检索策略发现持牌数据源中的候选
- 活动学习组件：Gaussian Process 基于画像嵌入学习判定并挑选下一个候选
- CSV/JSONL 输出对齐 Instantly/Smartlead 导入字段，无需列映射

## 适用场景

- 为冷邮件campaign生成带理由的合格 lead 列表
- 按 ICP 从持牌数据中筛出目标客户并导出到群发工具
- 以脚本或 agent 方式调用 status/find 的 JSON 输出

## 场景标签

 · 领域:销售/营销自动化

## 证据(README 行号)

> L20: OpenOutFind is a **self-hosted, open-source lead finder that qualifies for you**. You describe your product and you
> L39: 4. **An LLM qualifies each candidate** against your ICP and **writes down why**. A model of your ICP (Gaussian Proc
> L116: - ⚡ **One-command setup** — `uvx --from openoutfind outfind find 10`, configured by four environment variables, no

## 星数曲线

```mermaid
xychart-beta
    title "eracle/OpenOutFind 星数(近 16 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-29", "2026-12-03"]
    y-axis "stars" 22 --> 53
    line [27, 28, 24, 33, 36, 37, 40, 41, 42, 43, 44, 46, 48, 49, 50, 51]
```

2026-10-31 27 → 2026-12-03 51（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `30ee52671e13` · [字段定义](../../DATASET.md)*
