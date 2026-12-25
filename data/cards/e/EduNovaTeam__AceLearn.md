# EduNovaTeam/AceLearn

⭐ 8 · TypeScript · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/EduNovaTeam/AceLearn) · 组织维护 · 中文 README

**本机课件速读桌面应用：逐页 AI 讲解与页面问答**

AceLearn 是运行在本机的单用户课件速读桌面应用（Electron/TypeScript）：打开 PDF、PPTX、DOCX 或 Markdown 后，界面分为讲解列（对聚焦页流式生成讲解）、纵向预览（缩放与跳页）和聊天列（问题绑定当前页并可引用截图）。支持页面原地翻译、按页组织的会话管理，以及从问答中逐步记录用户画像与记忆笔记的学习记忆机制。无账号无云端存储，数据留在本地数据目录，仅向用户配置的 OpenAI 兼容模型端点发请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF/PPTX/DOCX/Markdown 逐页流式讲解与页面绑定问答
- 页面原地翻译，译文按页缓存
- 学习记忆：记录用户画像与笔记并可被回答引用
- 本地数据目录存储会话、讲解与记忆，无账号与云端存储

## 适用场景

- 逐页阅读 PDF/PPT 课件并获得讲解与答疑
- 将外文课件原地翻译成中文对照阅读
- 多轮学习中积累个人学习记忆辅助后续问答

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L21: AceLearn is a desktop app for speed-reading courseware on your own computer.
> L28: There is no account and no cloud storage: courseware, sessions and learning memory stay in a local data directory, 
> L140: - An OpenAI-compatible model endpoint; the model used for explanations should accept image input. A local server (

## 星数曲线

```mermaid
xychart-beta
    title "EduNovaTeam/AceLearn 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-24", "2026-12-25"]
    y-axis "stars" 3 --> 9
    line [4, 5, 6, 7, 8, 8]
```

2026-12-05 4 → 2026-12-25 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `160d494ea198` · [字段定义](../../DATASET.md)*
