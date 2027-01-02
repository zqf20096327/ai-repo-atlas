# daneb/ai-system-design-primer

⭐ 19 · Python · CC-BY-4.0 · 推送 2026-12-29 · [GitHub](https://github.com/daneb/ai-system-design-primer) · [官网](https://daneb.github.io/ai-system-design-primer/) · 个人维护

**面向工程师的 LLM 系统设计教程，含面试题解与 Anki 卡片**

以网站和仓库形式发布的 LLM 系统设计学习教材，仿照 Donne Martin 的 System Design Primer 结构组织：从 token/采样等基础概念，到成本/延迟/安全等权衡，再到网关、检索、agent、缓存、评测等组件章节，附 10 道系统设计题的解答与 34 个仅用 numpy/标准库的可运行实验。每页带 last_verified/review_by 日期标注与成熟度标签，内容以 CC BY 4.0、代码以 MIT 发布，可通过脚本生成 Anki 卡片。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按请求路径组织 3.x 组件章节（网关→护栏→检索→模型层→输出检查）
- 10 道带解答的 AI 系统设计面试题与学习进度表
- 34 个可运行实验，仅依赖 numpy/标准库，运行前先写下预测
- 每页标注成熟度与 last_verified/review_by 日期，过期自动检查

## 适用场景

- 准备 AI 系统设计面试或设计评审
- 学习 LLM 应用各组件（RAG、agent、护栏、评测）的权衡
- 查阅各云厂商对应能力的名称与映射
- 用 Anki 卡片按时间线复习知识点

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7: Learn how to design systems built on large language models: the trade-offs, the components, and the
> L23: It follows Donne Martin's System Design Primer:

## 星数曲线

```mermaid
xychart-beta
    title "daneb/ai-system-design-primer 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 20
    line [13, 14, 15, 16, 18, 19, 19]
```

2026-12-07 13 → 2027-01-02 19（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4b3ae67714b2` · [字段定义](../../DATASET.md)*
