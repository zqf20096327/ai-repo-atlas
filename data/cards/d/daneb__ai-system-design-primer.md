# daneb/ai-system-design-primer

⭐ 16 · Python · CC-BY-4.0 · 推送 2026-12-11 · [GitHub](https://github.com/daneb/ai-system-design-primer) · [官网](https://daneb.github.io/ai-system-design-primer/) · 个人维护

**面向工程师的 LLM 系统设计学习指南，附 Anki 卡片**

仿照 Donne Martin 的 System Design Primer 组织的 LLM 系统设计教程：以网站形式阅读，内容分为方法、权衡、组件（按请求顺序排列）、已解答设计题与附录五部分，每页标注稳定/前沿成熟度与 last_verified 复审日期。提供 34 个仅用 numpy 或标准库的可运行实验，脚本可生成 Anki 抽认卡与 TSV 卡组，另附学习进度指南与云服务映射。面向准备面试/设计评审或正在构建系统的工程师。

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

- 五部分主题索引，每页标注成熟度与 last_verified 复审机制
- 34 个可运行 lab，仅依赖 numpy 或标准库
- python3 scripts/primer.py 一条命令生成 Anki 卡组与 TSV
- OWASP、FINOS、EU AI Act 治理条目与 primer 章节交叉映射

## 适用场景

- 准备 LLM 系统设计面试或设计评审
- 按模式目录从问题出发查找 RAG、agent、guardrails 等模式
- 为新入门者规划按天/周/月的学习路径
- 构建系统时查阅某组件的权衡与云服务对照

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7: Learn how to design systems built on large language models: the trade-offs, the components, and the
> L36: **Learn how to design AI systems.** Each topic is a short page you can read in ten minutes, with a

## 星数曲线

```mermaid
xychart-beta
    title "daneb/ai-system-design-primer 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-23"]
    y-axis "stars" 12 --> 17
    line [13, 14, 15, 16, 16]
```

2026-12-07 13 → 2026-12-23 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `c065df65ce76` · [字段定义](../../DATASET.md)*
