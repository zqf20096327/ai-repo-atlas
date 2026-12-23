# tahiryildiz/insanca

⭐ 88 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/tahiryildiz/insanca) · 个人维护

**清除土耳其语文本中 AI 写作痕迹的 agent skill**

以纯 Markdown 形式分发的 agent skill，用于将 AI 生成的土耳其语文本重写为更自然的表达。机制上包含两部分：56 条用于识别 AI 写作痕迹的模式（分节奏、词汇、翻译腔、语气、格式、可信度六类），以及从真实土耳其语散文中提取的 25 条行文规则。附带一个仅依赖 Python 标准库的度量脚本，检测句子长度多样性、破折号/分号数量等结构指标，并预测文本类型与领域。适用于支持 skill 的环境（Claude Code、OpenCode、Codex 等）。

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

- 56 条 AI 写作痕迹模式 + 25 条真实土耳其语行文规则
- Python 标准库实现的度量脚本，无外部依赖、不联网
- 度量脚本可对比改写前后文本并与用户自有文风对照
- 全部为 Markdown 文件，可在支持 skill 的多种环境中运行

## 适用场景

- 改写 ChatGPT 等生成的土耳其语文章，去除机器痕迹
- 检测自己文本的句长多样性、破折号等结构指标
- 按文本类型（诗歌、规格书、邮件、小说）获取对应写作指南

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: İnsanca: yapay zeka metinlerini daha doğal, akıcı ve insanca hale getirir
> L9: İnsanca bu sorunu çözmek için var. Bir agent skill'i olarak metni alıyor, yapay zeka kokusunu tek tek teşhis ediyor 
> L132: Modeller saymakta kötü olduğu için bu sayıları artık bir betik tutuyor. `scripts/olcum.py` için Python'un standart

## 星数曲线

```mermaid
xychart-beta
    title "tahiryildiz/insanca 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 69 --> 89
    line [70, 72, 73, 75, 77, 80, 81, 83, 84, 85, 86, 88, 88]
```

2026-11-24 70 → 2026-12-23 88（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `de107c749d7d` · [字段定义](../../DATASET.md)*
