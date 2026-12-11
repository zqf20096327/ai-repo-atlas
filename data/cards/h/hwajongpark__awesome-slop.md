# hwajongpark/awesome-slop

⭐ 10 · CC0-1.0 · 推送 2026-11-26 · [GitHub](https://github.com/hwajongpark/awesome-slop) · 个人维护 · 中文 README

**按语言组织、用于捕捉与修正 AI 生成痕迹的工具与文献清单**

该仓库是一份 awesome 类清单，收录检测与修正 "AI slop"（文本的机器生成痕迹）的工具、研究与词表。结构分为四部分：量化 AI 文本特征的研究论文、本地或 CI 中运行的 linter 工具、AI 生成文本分类器（含基准数据集），以及生成时或事后去除痕迹的 humanizer 工具；另按英语、韩语（번역투）、俄语（канцелярит）、中文（公文腔）、日语、越南语、菲律宾语分节列出各语言的词表与指南。README 附带免责声明：维护者同时维护清单中收录的 slop-gate。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按语言组织的 slop 特征与工具索引（韩/俄/中/日/越/菲/英）
- 收录检测基准与论文：RAID、M4、DetectGPT、Liang et al. 等研究
- 含 linter、分类器、humanizer 三类工具的分区清单
- 提供各语言 JSON 格式的特征词表入口

## 适用场景

- 为多语言出版物寻找检查机器生成痕迹的 linter 工具
- 查阅 AI 文本检测领域的基准与论文入口
- 为韩语/中文等语言修正翻译腔或公文腔写法查找资料

## 场景标签

`精选清单` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: > Tools, research, and word-lists for catching and fixing **AI slop**: the tells that mark writing as machine-genera
> L5: Most "AI detector" products are black boxes built and evaluated mainly on English, and they misfire even there: they

## 星数曲线

```mermaid
xychart-beta
    title "hwajongpark/awesome-slop 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-07 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `3fd52a0d747e` · [字段定义](../../DATASET.md)*
