# rollingSirius/equity-research-skill

⭐ 509 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/rollingSirius/equity-research-skill) · [官网](https://x.com/rollingSirius) · 个人维护 · 中文 README

**面向投资者的 AI 单只股票深度研报技能**

一个供 AI 工具加载的股票研究技能：以机构研究纪律输出九章个股深度报告与财报深度解读，报告围绕预期差组织，估值前先做盈余质量审查（应计质量、Beneish M-Score 等给出 A–D 评级，C/D 级否决买入动作）。附带的 dcf.py、industry_valuation.py 等脚本以 JSON 输入输出执行 DCF/EPV/EVA 等，保留假设与计算过程以支持复现。覆盖美股、港股与 A 股，含 20 个行业附录，提供中英文文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九章节单股深度报告与财报深度解读两种模式
- 脚本化估值：DCF、反向 DCF、EPV、EVA、蒙特卡洛，JSON 输入输出可复现
- A–D 盈余质量评级，C/D 级否决买入动作
- 覆盖美/港/A 三地市场与 20 个行业专属附录

## 适用场景

- 系统性研究一家首次覆盖的公司并产出深度报告
- 财报发布后评估业绩真正改变了什么
- 对估值结论做可复现的校准与反向 DCF 验算

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L11: **Possibly the deepest AI equity-research skill.**
> L13: The goal of this skill is not to generate a few paragraphs of stock summary, but to make AI tools follow something 

## 星数曲线

```mermaid
xychart-beta
    title "rollingSirius/equity-research-skill 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 491 --> 510
    line [492, 494, 495, 497, 499, 500, 501, 502, 503, 504, 505, 506, 508, 509, 509]
```

2026-12-04 492 → 2027-01-02 509（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `99d403f6e4fa` · [字段定义](../../DATASET.md)*
