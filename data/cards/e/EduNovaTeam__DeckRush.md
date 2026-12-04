# EduNovaTeam/DeckRush

⭐ 4 · TypeScript · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/EduNovaTeam/DeckRush) · 组织维护 · 中文 README

**本机运行的课件速读工具：逐页 AI 讲解与页级问答**

DeckRush 是基于 Electron 的本地单用户桌面应用，打开 PDF、PPTX、DOCX 或 Markdown 后界面分为讲解、预览、聊天三栏：对焦点页流式生成讲解，问题绑定当前页并支持引用与截图，翻译可在原文位置替换或对照显示。学习记忆从提问中记录用户背景与偏好供讲解参考。数据全部存于本地 SQLite 数据目录，仅连接用户配置的 OpenAI 兼容模型端点；包未代码签名，首次启动需手动放行。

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

- 逐页流式讲解与页绑定问答，支持多会话标签与引用/截图
- 译文按页缓存的原位翻译，支持 20 种源语言与对照显示
- 学习记忆：用户画像与记忆条目可编辑、回滚、停用
- 无账号无云存储，仅连接自配的 OpenAI 兼容模型端点

## 适用场景

- 打开课件 PDF/PPT/Word 后逐页获取讲解并就地提问
- 阅读外文课件时在原文位置查看翻译
- 让工具逐步记住自己的学习背景与偏好

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L21: DeckRush is a desktop app for speed-reading courseware on your own computer.
> L28: There is no account and no cloud storage: courseware, sessions and learning memory stay in a local data directory, 
> L140: - An OpenAI-compatible model endpoint; the model used for explanations should accept image input. A local server (

## 星数曲线

```mermaid
xychart-beta
    title "EduNovaTeam/DeckRush 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-04"]
    y-axis "stars" 2 --> 5
    line [3, 4]
```

2026-12-02 3 → 2026-12-04 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `1d5f8f84e404` · [字段定义](../../DATASET.md)*
