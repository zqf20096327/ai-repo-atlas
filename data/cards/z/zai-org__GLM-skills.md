# zai-org/GLM-skills

⭐ 482 · Python · Apache-2.0 · 推送 2026-04-15 · [GitHub](https://github.com/zai-org/GLM-skills) · 组织维护 · 中文 README

**GLM 系列模型官方技能合集：面向 AI 编码 agent 的技能包**

由 zai-org 维护的官方技能仓库，将原先分散在各模型仓库的技能整合为统一集合，供 Claude Code、OpenCode、OpenClaw、AutoClaw 等 agent 架构使用。技能分四类：GLM-V 多模态（图像描述、目标定位、简历筛选、股票分析等 10 项）、GLM-OCR（文本/公式/手写/表格提取 5 项）、GLM-Image（文生图 1 项）及元技能（技能发现安装指南）。安装支持 Clawhub 的 npx 命令或 GitHub 克隆，多数技能需设置 ZHIPU_API_KEY。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GLM-V 多模态技能 10 项（描述/定位/PDF 转换/简历筛选/股票分析等）
- GLM-OCR 5 项：通用文本、LaTeX 公式、手写、表格、SDK 解析
- glm-image-gen 文生图技能与 glm-master-skill 技能发现指南
- 通过 npx clawhub 安装单个或批量安装技能

## 适用场景

- 为 AI 编码 agent 配备 GLM 视觉/OCR/图像生成能力
- 将 PDF 论档转为演示文稿或学术网站
- 提取图像中的文本、数学公式与表格

## 场景标签

`OCR` `图像生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L5: Official skills for the GLM family of models, designed for agent architectures including Claude Code, OpenCode, Open
> L7: This repository consolidates skills originally distributed across individual model repos into a single, unified coll

## 星数曲线

```mermaid
xychart-beta
    title "zai-org/GLM-skills 星数(近 14 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-21", "2026-11-22", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02"]
    y-axis "stars" 472 --> 483
    line [475, 473, 476, 473, 475, 476, 477, 478, 477, 478, 479, 478, 479, 482]
```

2026-10-30 475 → 2026-12-02 482（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-21 · 置信度 high · 依据 README sha `4bf1e15962cf` · [字段定义](../../DATASET.md)*
