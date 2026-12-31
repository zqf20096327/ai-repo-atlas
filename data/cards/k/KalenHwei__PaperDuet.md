# KalenHwei/PaperDuet

⭐ 122 · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/KalenHwei/PaperDuet) · [官网](https://paperduet.com) · 个人维护 · 中文 README

**Mac/Win 双栏对照的本地离线 AI 论文翻译阅读器**

一款面向论文阅读的桌面应用：打开 PDF 后原文与译文左右分页对照，滚动联动、段落级高亮互指，公式、图表位置保持不变。翻译默认由本地模型完成（内置 9 个可选翻译模型，首次启动下载，约 0.3–8 GB），也可改用自己的 API key 接入在线服务。附带 AI Search 跨库检索、双语笔记标注、PDF/Markdown 导出、阅读时长统计与论文星图视图。提供 Mac（Apple silicon）、Windows、Linux 与 Android 安装包，采用 PolyForm 非商业许可，商业使用需联系获取许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原文与译文逐页对照，滚动联动与段落级双向高亮
- 本地翻译模型离线运行，无需账号登录，论文不出本机
- 自动校验公式、数字与语序，翻译失败自动重试并维护术语表
- 支持复用 LM Studio/llama.cpp/Hugging Face 已下载的兼容模型文件

## 适用场景

- 离线逐段精读外文论文并对照翻译
- 在译文上做高亮笔记后导出带标注的 PDF 供 Zotero 使用
- 按阅读记录回顾每周读了哪些方向的论文

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L31: Translate with a local model or your own API key.
> L82: Choose a model on first launch. Once you’ve downloaded it, you can translate offline. To switch, go to Settings › M
> L168: Select **Use an API** and enter your key for OpenAI, Claude, DeepSeek, Qwen, Kimi, GLM, Doubao, or another OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "KalenHwei/PaperDuet 星数(近 18 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 85 --> 125
    line [88, 90, 92, 94, 99, 100, 101, 102, 104, 106, 107, 108, 110, 111, 113, 115, 116, 122]
```

2026-12-01 88 → 2026-12-31 122（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5a505bdba2bf` · [字段定义](../../DATASET.md)*
