# seeyouagain-laoda/comfy-minimax-h3-tutorial

⭐ 12 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/seeyouagain-laoda/comfy-minimax-h3-tutorial) · 个人维护 · 中文 README

**面向 AI Agent 的 MiniMax-H3 本地视频短剧生成教程**

以 ComfyUI 内置 MiniMax-H3 节点为核心的实战教程仓库，围绕一个 DeepSeek 社区拟人角色跑通从参考图、提示词规范、分镜节奏到多段接续成片的全流程，附三个实测案例（10s/20s/31s 成片、逐帧验收与未达成记录）、模型权重清单与下载直链、以及给 Agent 执行的操作手册和 Python 脚本。文档与代码由 AI 生成，作者声明未经人类专家审校；仓库本身不托管模型权重，硬件门槛为 12GB 显存起步。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 三个实测成片案例，含逐帧验收拼图与如实记录的失败项
- Minimax-H3 权重清单与选型依据（仓库不托管权重）
- 面向 AI Agent 的操作手册：27 条避坑、决策树、验收清单
- 提供分镜编排、双角色快剪、权重下载等配套脚本

## 适用场景

- 在消费级显卡上本地生成多角色动漫短剧
- 让 AI Agent 按教程规范自动跑通视频生成流水线
- 学习 ComfyUI 里 MiniMax-H3 的提示词与多段接续做法

## 场景标签

`视频生成` `教程课程` · 领域:内容生成

## 证据(README 行号)

> L1: # 基于 Comfy 和 MiniMax H3 的实战教程 —— 以 DeepSeek 鲸鱼娘为例
> L230: **换句话说：这份教程是写给 Agent 当"操作手册"的，不是写给人当"入门教程"的。**
> L272: MiniMax-H3 是目前开源视频模型里**少数能在一张消费级显卡上跑出多段连贯剧情**的模型。

## 星数曲线

```mermaid
xychart-beta
    title "seeyouagain-laoda/comfy-minimax-h3-tutorial 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-10", "2026-11-19", "2026-12-12", "2026-12-23", "2026-12-24", "2026-12-29"]
    y-axis "stars" 5 --> 13
    line [6, 7, 8, 10, 11, 12, 12]
```

2026-11-07 6 → 2026-12-29 12（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `fbdabb56a5b9` · [字段定义](../../DATASET.md)*
