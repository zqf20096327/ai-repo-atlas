# Timaga/noda-local-ai-notes

⭐ 101 · JavaScript · NOASSERTION · 推送 2026-11-18 · [GitHub](https://github.com/Timaga/noda-local-ai-notes) · 个人维护

**给 Windows 用户的本地 AI Markdown 笔记与知识库应用**

Local-first 笔记应用，个人知识库以 Markdown 文件保存在用户自选的项目文件夹中。功能包括快速捕获（快捷键队列）、Markdown 编辑器、可选的 AI 标题与标签、知识图谱、语义搜索以及带可点击来源笔记与引文的本地聊天。笔记处理与聊天通过安装在本地的模型在用户电脑上运行，正常工作流不调用托管模型 API；首次设置需联网下载模型（语义搜索模型约 1.1 GB）。微调被禁用；处理配置目前支持俄语和英语；Windows 安装包未签名。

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

- 本地推理：笔记处理与聊天在本机运行，无需托管模型 API
- 带来源链接与引文的本地检索聊天
- 知识图谱、语义搜索与反向链接
- 提供 10 种界面语言，安装包与源码构建两种途径

## 适用场景

- 在本地 Markdown 笔记上做语义搜索与跨笔记问答
- 用知识图谱浏览笔记之间的连接关系
- 项目制管理笔记：每个项目独立文件夹、索引与聊天历史

## 场景标签

`知识库管理` `知识图谱` `语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L15: Noda is a local-first AI note-taking app for Windows that keeps your personal knowledge base in Markdown files. It 
> L17: The app runs note processing and chat on your computer using installed models. Initial setup and model downloads re
> L28: |Ask a question across your notes|Use local retrieval and chat with clickable source notes and quotations.|

## 星数曲线

```mermaid
xychart-beta
    title "Timaga/noda-local-ai-notes 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-20"]
    y-axis "stars" 100 --> 106
    line [104, 105, 104, 105, 104, 103, 102, 103, 104, 105, 103, 102, 101]
```

2026-11-21 104 → 2026-12-20 101（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `ca8bedc8db18` · [字段定义](../../DATASET.md)*
