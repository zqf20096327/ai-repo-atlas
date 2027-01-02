# mohdaffan01/knault

⭐ 10 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mohdaffan01/knault) · 个人维护

**把 PDF/讲义转为交互式知识图谱与笔记的本地优先学习工具**

knault（Knowledge Vault）是本地优先的知识管理桌面/Web 应用：上传 PDF、DOCX、PPTX、Markdown、TXT 后本地解析分块，用 Groq 或 Google Gemini API（或离线标题解析器）自动生成层级思维导图，每个节点可跳转原文页、附加彩色便签、标记阅读进度，并生成 Short/Medium/Detailed/Direct 四种 Markdown 笔记，可导出独立离线 .html 与 .png。提供 Electron 桌面包（Windows/macOS/Linux）与 Docker/Web 部署，无需外部数据库，数据全部保存在本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动构建多级知识图谱，节点可对照原文页阅读
- 支持 Groq（3 模型轮换）与 Google Gemini API key，另有离线解析回退，无需订阅
- 导出自包含交互式离线 .html 思维导图与高清 .png
- 每节点彩色便签与父子级联阅读进度跟踪

## 适用场景

- 把整本教材或讲义自动整理成可视化复习导图
- 点击图谱节点直接对照 PDF 原文页学习
- 无网络或无 API key 环境下用离线模式整理文档
- 给知识点贴便签并跟踪各主题的复习进度

## 场景标签

`知识库管理` `知识图谱` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L41:  **Works With or Without AI (No Forced Subscription)**
> L118:  - **Offline Heading Parser Fallback:** Works without any API key or internet.
> L113: - **Multi-Format Upload:** Supports `.pdf`, `.md`, `.markdown`, `.txt`, `.docx`, and `.pptx` grouped into subject 

## 星数曲线

```mermaid
xychart-beta
    title "mohdaffan01/knault 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `05e77f3d0e86` · [字段定义](../../DATASET.md)*
