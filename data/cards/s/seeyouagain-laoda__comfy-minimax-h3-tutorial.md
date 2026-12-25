# seeyouagain-laoda/comfy-minimax-h3-tutorial

⭐ 12 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/seeyouagain-laoda/comfy-minimax-h3-tutorial) · 个人维护 · 中文 README

**写给 Agent 与用户的 ComfyUI+MiniMax-H3 本地视频生成实战教程**

围绕 ComfyUI 内置 MiniMax-H3 节点的视频生成教程，覆盖硬件要求（12–16 GB 显存）、约 57 GB 权重清单与下载地址、提示词六段式规范、分镜节奏、两段接续与排查文档，并附两个实测案例成片与失败记录。定位是让 AI Agent 照规范执行整个短剧制作流水线，配套 scripts/ 编排脚本；文档与代码声明全部由 AI 生成、未经人类专家审校。本仓库不托管模型权重。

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

- ComfyUI 内置 MiniMax-H3 节点的本地视频生成完整流程（显存最低 12 GB）
- 权重清单 + 下载直链 + 选型理由（references/models.md）
- 两个实测案例：10 秒单段与 20 秒两段 latent 接续，含逐帧验收与实测不足记录
- 面向 Agent 的组织方式：参数写死、验收清单、排查决策树

## 适用场景

- 在消费级显卡上用 ComfyUI 生成本地多段剧情短剧
- 给 AI Agent 提供可机械执行的视频生成操作手册
- 为角色一致性、两段接续、慢动作感等问题查找排查方案

## 场景标签

`视频生成` `教程课程` · 领域:内容生成

## 证据(README 行号)

> L1: # 基于 Comfy 和 MiniMax H3 的实战教程 —— 以 DeepSeek 鲸鱼娘为例
> L193: |**`references/agent-playbook-full.md`**|⭐⭐ **Agent 完整作战手册**（约 1860 行）：12步端到端流程 + 27 条避坑 + 日式异世界战斗提示词库|
> L220: **换句话说：这份教程是写给 Agent 当"操作手册"的，不是写给人当"入门教程"的。**

## 星数曲线

```mermaid
xychart-beta
    title "seeyouagain-laoda/comfy-minimax-h3-tutorial 星数(近 7 点)"
    x-axis ["2026-10-31", "2026-11-10", "2026-11-19", "2026-12-12", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 5 --> 13
    line [6, 7, 8, 10, 11, 12, 12]
```

2026-10-31 6 → 2026-12-25 12（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `41254673e5cc` · [字段定义](../../DATASET.md)*
