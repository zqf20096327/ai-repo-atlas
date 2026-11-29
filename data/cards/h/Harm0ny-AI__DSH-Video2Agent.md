# Harm0ny-AI/DSH-Video2Agent

⭐ 9 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/Harm0ny-AI/DSH-Video2Agent) · [官网](https://awesome-dsh-plugin.com/p/Harm0ny-AI/DSH-Video2Agent--packages-dsh-video2agent/) · 组织维护 · 中文 README

**给 Agent 提供视频检索与理解的 DSH 插件**

Video2Agent 以 DSH 插件和 CLI 双形态提供：将 B 站收藏夹/历史、抖音收藏/喜欢及本地视频转写（字幕/ASR）、OCR 画面文字、场景切分与关键帧提取后存成本地知识库，供用户提问和多条（1–10 条）视频对比，答案带时间码并可回取原帧核对。默认本地处理，云端 ASR/OCR 与 B 站/抖音登录为可选；无字幕时 ASR 模型需显式下载。Video-MME 90 题子集自报 87.8。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- B 站/抖音收藏夹与本地视频统一入库，支持 1–10 条批量对比
- 答案带时间码，图文同帧，可回原片核对
- 本地优先：转写/抽帧/OCR 在本机跑，无需 GPU 与 API Key
- 注册 DSH 的 video2agent 工具与 /video 命令

## 适用场景

- 把 B 站、抖音收藏夹变成可搜索的本地知识库
- 让 Agent 回答问题时引用视频里的具体时间码和画面
- 多条教程/评测视频横向对比挑出最值得看的
- 长电影/长课程先看结构再决定深入哪一段

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L11:  让 Agent 拥有视频检索和理解能力。
> L13:  想要Agent获得视频检索和理解能力？欢迎选择Video2Agent！一键安装，让Agent获取顶尖视频理解能力，并获取网络视频作为信息源。读收藏夹、看长视频、多条对比，答案都能回原片核对（Video-MME 87.8%）；默认
> L81: 同一份视频库，也是 Agent 的信息源：`video2agent` 工具 + `/video` 命令，让 Agent 回答前先查视频库，引用具体时间码和画面。B 站按关键词、UP 主、发布时间找片；抖音链接、本地文件走同一套索引


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f76c5dd5cf5b` · [字段定义](../../DATASET.md)*
