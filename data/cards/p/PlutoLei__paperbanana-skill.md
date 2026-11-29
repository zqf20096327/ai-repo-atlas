# PlutoLei/paperbanana-skill

⭐ 64 · Python · MIT · 推送 2026-11-02 · [GitHub](https://github.com/PlutoLei/paperbanana-skill) · [官网](https://github.com/PlutoLei/paperbanana-skill#quick-start) · 个人维护 · 中文 README

**为 Claude Code/Codex 生成学术图表与可编辑幻灯片的 agent 技能**

一组供 Codex 与 Claude Code 使用的 agent skills，包含 `paperbanana`（科学图表）与 `paperbanana-slide-deck`（幻灯组）两个技能：将方法描述转为科研插图、一致风格的图片幻灯组，或原生可编辑的 PPTX 对象。生成走配置的 Python 后端管线（检索、规划、样式、生成与 Critic 审查），宿主、图像 provider 与审查 provider 角色分离；可编辑渲染器位于本仓库。CI 校验技能清单与 PPTX 渲染，README 明确提示图像输出可能含文本/图示错误，需人工复核后再发表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两种幻灯输出模式：整页图片或原生可编辑 PPTX 对象
- 生成管线含检索、规划、样式、生成与 Critic 审查环节
- 宿主、图像 provider、审查 provider 三种角色分离配置
- 提供 Claude Code plugin marketplace 安装与 Codex skills 安装方式

## 适用场景

- 把论文方法描述转成出版级科研示意图
- 为课程或汇报生成风格一致的学习模型图解幻灯组
- 生成含可编辑图表与表格的 PowerPoint 研究简报

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L13: Turn a methods description into a scientific figure, build a consistent image deck, or create PowerPoint objects yo
> L29: |**Scientific figure**|`paperbanana` + the Python backend, with image and review providers configured|
> L69: - **`paperbanana`** guides figure, plot and slide requests through the configured Python pipeline: retrieval, plann

## 星数曲线

```mermaid
xychart-beta
    title "PlutoLei/paperbanana-skill 星数(近 11 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-21", "2026-11-29"]
    y-axis "stars" 54 --> 65
    line [56, 57, 58, 59, 60, 55, 60, 61, 62, 64, 64]
```

2026-10-27 56 → 2026-11-29 64（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8132a5325758` · [字段定义](../../DATASET.md)*
