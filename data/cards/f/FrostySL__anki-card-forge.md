# FrostySL/anki-card-forge

⭐ 10 · Python · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/FrostySL/anki-card-forge) · 个人维护

**配合 AI 助手把 PDF 和讲义生成 Anki 卡片组的本地工具集**

一组本地命令行工具与工作流文件，供用户在支持项目访问的 AI 编码助手中使用：助手读取源文档并撰写 .cards.json 卡片内容，工具负责源预处理、基于源文的地基校验、视觉自检预览、用 Anki 引擎在临时集合中导入渲染验证，并生成 .apkg 包。仓库本身不调用模型 API、不需要任何模型 key，模型由用户另行选择的助手提供。Windows 11 x64 提供免安装脚本，Linux/WSL2 需 Docker。可选 AnkiConnect 直接导入桌面 Anki。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仓库不做模型 API 调用、无需 provider key，工作流与 AI 助手无关
- 卡片经真实 Anki 引擎导入渲染验证后交付 .apkg
- 浏览器本地预览支持逐卡反馈，界面含简体中文等 6 种语言
- 支持图像遮挡卡与更新已学习卡组时保留学习进度

## 适用场景

- 把课程讲义和幻灯片批量做成 Anki 复习卡组
- 用熟悉的 AI 助手对任意语言/学科的资料出卡
- 导入前在浏览器中逐卡审阅并提交修改意见

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L54: Your assistant reads your source and writes the cards. The local tools prepare
> L58: **The repository makes no model API calls and needs no provider API key.**
> L69: - **An AI assistant with project access.** Open this project folder in an

## 星数曲线

```mermaid
xychart-beta
    title "FrostySL/anki-card-forge 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `00d06ea342e7` · [字段定义](../../DATASET.md)*
