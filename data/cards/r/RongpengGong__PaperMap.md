# RongpengGong/PaperMap

⭐ 5 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/RongpengGong/PaperMap) · 个人维护 · 中文 README

**给科研人员的本地文献库：PDF 阅读器+证据笔记+AI 协作**

面向 macOS 与 Windows 的本地文献管理与 PDF 阅读器，覆盖文献收集（DOI/PMID/BibTeX 导入、OpenAlex/PubMed/bioRxiv 追踪）、精读摘录（证据笔记带页码回查）、知识地图、项目回顾与写作引用核对等环节。AI 能力包括划词提问、AI 评分、智能体小队与会议室讨论，需用户自行连接 ChatGPT/Claude 订阅或 API。数据存本机 SQLite，Markdown 可用 Obsidian 打开；提供安装包与源码运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 证据笔记保留原句与页码，可定位回 PDF 上下文
- 写作页逐句核对引用，输出支持/未找到依据等判定
- 智能体小队与会议室多角色协作，可设模型与预算
- 数据本地保存，Markdown 可被 Obsidian 直接打开

## 适用场景

- 组会选论文时按研究视角筛选并查看推荐理由
- 读论文时把支撑判断的原句摘录为证据笔记
- 写稿时逐句核对手稿引用是否有原文依据
- 多设备场景下手机离线读文献并同步摘录

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: **本地文献库、PDF 阅读器和研究写作工具，适用于 macOS 和 Windows。** 在 PaperMap 里，你可以从一篇新论文开始，把值得引用的原句和图表留在研究问题下。几个月后写稿，仍能从一句话回到当时读过的那一页。
> L168: - **模型与费用。** 可连接支持的 ChatGPT、Claude、Antigravity 订阅，或使用 DeepSeek、OpenAI、Anthropic 等 API 和兼容端点。使用远程模型或翻译服务时，相关文本或图片会发

## 星数曲线

```mermaid
xychart-beta
    title "RongpengGong/PaperMap 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-20"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-19 5 → 2026-12-20 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f0523dd8528e` · [字段定义](../../DATASET.md)*
