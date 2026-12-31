# shenminglinyi/PlotPilot

⭐ 1,504 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/shenminglinyi/PlotPilot) · 个人维护 · 中文 README

**本地运行的 AI 长篇小说创作工具，作者与爱好者用**

PlotPilot（墨枢）是一款本地优先的 AI 小说创作工具，提供 Windows/macOS 桌面应用（Tauri）与 Web 版。核心工作台覆盖卷章规划、正文撰稿（辅助/托管两种模式）、人物关系知识图谱、伏笔账本与章节检查；「入戏」模块支持从原文或一句话开局做互动演绎，角色会主动发消息、分支可回看，不连接模型也能玩预置剧情。数据默认存本地 SQLite；AI 功能调用用户自配的模型服务，可导出 EPUB/DOCX/PDF/Markdown。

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

- 知识图谱与全书事实检索，支持跨章节查伏笔与人物关系
- 「入戏」互动演绎：角色有自主行为，分支路线可分别回看
- 支持 OpenAI 兼容接口、Anthropic、Gemini、火山方舟等多服务商
- 源码运行提供 FastAPI 后端 + Vue 3 前端，本地 SQLite 存储与系统凭据管理

## 适用场景

- 规划并撰写几十万字长篇小说，追踪伏笔与人物设定
- 连接自选模型让 AI 托管推进章节，人工审阅后定稿
- 把自己的小说章节导入「入戏」做分支互动演绎
- 完稿后导出 EPUB/DOCX 等格式分发

## 场景标签

`AI 写作` `知识图谱` `RAG` · 领域:内容生成

## 证据(README 行号)

> L28: **写长篇小说，也能走进书里做主角。** PlotPilot 是一款在本地运行的 AI 小说创作工具，提供 Windows、macOS 桌面应用和 Web 版。你可以在同一个工作台里规划卷章、写正文、查人物关系和追踪伏笔。
> L56: 从书架打开 **AI 控制台**，也可以在工作台选择 **AI 工具 → AI 控制台**。选择服务商，填写接入地址和 API Key，从列表选取或手动填写模型 ID。支持 OpenAI 兼容接口、Anthropic、Gemini

## 星数曲线

```mermaid
xychart-beta
    title "shenminglinyi/PlotPilot 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1497 --> 1505
    line [1498, 1502, 1504]
```

2026-12-28 1,498 → 2026-12-31 1,504（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `04a7801598fb` · [字段定义](../../DATASET.md)*
