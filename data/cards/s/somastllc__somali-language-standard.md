# somastllc/somali-language-standard

⭐ 109 · Rust · MIT · 推送 2026-10-28 · [GitHub](https://github.com/somastllc/somali-language-standard) · [官网](https://www.goobolabs.so) · 组织维护

**索马里语的开放机器可读标准（正字法/语法/术语/AI资源）**

SLS 为索马里语定义正字法、语法、术语、翻译指南与 AI/基准资源，以版本化、可引用的 RFC 式目录形式发布。内容以 schema 校验的结构化记录组织，每条事实携带溯源；数据采用 JSONL 格式，包含词库、平行翻译对与语料库，评测资源与训练资源严格分离以防污染。仓库配有 Rust 校验器与 PR 校验工作流，规范经 RFC 式生命周期发布，目前无 Stable 状态标准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RFC 式编号标准目录（SLS-XXXX），支持可证伪的合规声明
- JSONL 机器优先数据：词库、平行翻译对、语料库，均 schema 校验并带溯源
- AI 资源与基准（提示词、指令数据集、评测套件）严格分离防污染
- Rust 仓库校验器与 PR 校验工作流已就位（v0.3.0）

## 适用场景

- 为索马里语 NLP 系统提供权威语法与术语参考
- 为低资源语言模型训练构建指令数据集与评测基准
- 翻译系统对照标准实现索马里语支持

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: SLS defines grammar, orthography, terminology, translation guidance, style
> L44: - **AI resources and benchmarks**: prompts, instruction datasets, and
> L51: Somali is spoken by over 20 million people, yet it remains severely

## 星数曲线

```mermaid
xychart-beta
    title "somastllc/somali-language-standard 星数(近 3 点)"
    x-axis ["2026-10-26", "2026-11-08", "2026-11-28"]
    y-axis "stars" 107 --> 110
    line [108, 109, 109]
```

2026-10-26 108 → 2026-11-28 109（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `b541f0f7f731` · [字段定义](../../DATASET.md)*
