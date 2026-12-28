# AryamanSi17/synthetic-consumer-research

⭐ 18 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/AryamanSi17/synthetic-consumer-research) · [官网](https://synthetic.aryaman.club) · 个人维护

**让 Agent 用 LLM 人设模拟消费者问卷并给出 SSR 购买意愿评分**

一个以 SKILL.md 形式分发的 Agent Skill，配合 Python 脚本（simulate.py/ssr.py/compare.py/interview.py）运行：为产品概念生成带人口属性的合成消费者人设，逐人调用 LLM 收集自由文本回答，再通过 Semantic Similarity Rating（对回答与各评级参考句做余弦相似度并归一化）输出 1-5 购买意愿分布、top-2-box 占比与分组报告。安装到 Claude Code、Codex、Cursor、Google Antigravity、Gemini CLI 等 skills 文件夹，也可在终端独立运行；另有托管网页版。方法来自 arXiv 2510.08338 论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SSR 评分：余弦相似度映射到 1-5 评级概率分布，并平均六组参考句
- 每个 persona 独立 LLM 调用，支持 --dry-run 估算规模、失败重试与假模型演示
- 可选扩展：文案措辞对比（compare.py）与把反对意见转成访谈问题（interview.py）
- 嵌入后端可选 OpenAI text-embedding-3-small 或本地 sentence-transformers（BAAI/bge-small-en-v1.5）

## 适用场景

- 产品概念测试：花钱做真实调研前先在 100 个合成消费者上验证想法
- 定价与文案检查：比较不同措辞或版本的购买意愿差异
- 广告/落地页文案的效果预估
- 将模拟回答中的主要反对意见转成真实客户访谈提纲

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Test a product idea on 100 simulated customers in a few minutes.** This is an open Agent Skill (`SKILL.md`) that w
> L49: 1. **Creates synthetic consumers:** personas with realistic ages, incomes, jobs and locations for your target marke
> L51: 3. **Scores every answer with SSR.** Each answer becomes a probability for each rating from 1 to 5, not a single gu

## 星数曲线

```mermaid
xychart-beta
    title "AryamanSi17/synthetic-consumer-research 星数(近 12 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28"]
    y-axis "stars" 5 --> 19
    line [6, 7, 8, 12, 14, 15, 16, 17, 18, 17, 18, 18]
```

2026-11-29 6 → 2026-12-28 18（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `fd308c43689a` · [字段定义](../../DATASET.md)*
