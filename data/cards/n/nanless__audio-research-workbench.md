# nanless/audio-research-workbench

⭐ 54 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/nanless/audio-research-workbench) · [官网](https://nanless.github.io/audio-research-portal/) · 个人维护 · 中文 README

**面向语音/音频/音乐 AI 研究者的论文日更与中文精读生产引擎**

由三个开源组件组成：内容生产引擎（本仓库）、Hugo 公开知识门户、macOS/Android 原生只读客户端。引擎默认通过 LLM/API 管线完成 arXiv 与顶会论文的抓取去重、筛选、四文件来源封存（SHA-256）、深度分析、八维评分与九维分类，生成 5,000–18,000 字中文 Reader 长文，经程序规则、正文与原图审查及 Hugo 实构建三层门禁后推送发布。维护者需 Node 与 Python 环境、模型密钥及 HTTP CONNECT 代理；读者阅读门户或客户端无需 API 密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 日更/会议/历史三条流程：抓取去重、四文件封存、分析评分、三层审查推送
- macOS（AppKit+PDFKit 双栏）与 Android 原生离线客户端，支持 Zotero 归档与坚果云 WebDAV 同步
- 分级推理与静态前缀缓存、账号池调度与不可变用量账本
- 公开门户归档 9,400+ 篇中文精读与 19 届顶会专题，支持 ⌘K 检索与 BibTeX/RIS/Obsidian 导出

## 适用场景

- 每天追踪语音、音乐与 Audio LLM 方向的 arXiv 新作
- 查阅论文的中文深度精读并对照原 PDF 核验数字与公式
- 在 Mac/Android 离线阅读快照并收听每日播客
- 自建内容生产引擎维护音频领域研究日报

## 场景标签

`科研工具` `文档解析` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L16: 语音、音乐、声学与 Audio LLM 方向每天在 arXiv 和顶会涌出几十篇新作——只扫摘要容易漏掉关键约束，逐篇啃原 PDF 又往往耗掉整个上午。**音频研究工作台（Audio Research Workbench）**把日
> L20: - **内容生产引擎（本仓库）**：默认通过语言模型服务（LLM/API）完成抓取去重、筛选、四文件来源封存、深度分析、八维评分、九维分类与面向初学研究者的中文长文（代码中称 **Reader**），全部通过三层审查门禁后才推送发
> L103: 2. **准备运行时与 `.env`**：按 安装与配置 准备 Node（`>=20.18.1 <21 || >=22.3.0`）、Python 3.11+（`scripts/python-runtime.sh` 优先 `.ve

## 星数曲线

```mermaid
xychart-beta
    title "nanless/audio-research-workbench 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-25", "2026-12-26"]
    y-axis "stars" 44 --> 55
    line [45, 46, 48, 49, 53, 54, 54]
```

2026-11-28 45 → 2026-12-26 54（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `886af4716b7f` · [字段定义](../../DATASET.md)*
