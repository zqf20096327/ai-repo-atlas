# Pikselkroken/pixlstash

⭐ 167 · Python · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/Pikselkroken/pixlstash) · [官网](http://pixlstash.dev/) · 组织维护

**面向摄影师与创作者的本地图片库：AI 检索、打标、生成与 LoRA 训练**

PixlStash 是一款跨平台桌面应用（另有浏览器界面的 headless 服务形态），用于检索、打标、评分和整理大规模图片收藏。内置 CLIP 语义搜索、InsightFace 人脸识别与聚类、多种打标/描述引擎、异常与缺陷检测、目标检测分割；双向对接 ComfyUI 执行生成与局部重绘工作流，并通过 AI-toolkit 在本地 GPU 上训练 LoRA。所有模型本地运行，声明不使用云端 API；提供 REST API、MCP 服务与 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLIP 语义搜索覆盖全库，含图片内文字的匹配
- InsightFace 人脸识别聚类，支持按人脸/相似度检索
- 双向 ComfyUI 集成与工作流卡片、recipe 保存复用
- 基于 AI-toolkit 的本地 LoRA 训练与训练运行管理

## 适用场景

- 整理数万张照片，按内容、人脸或图中文字检索
- 用本地模型给图片批量打标并在审核队列中复核
- 连接 ComfyUI 生成/重绘图片并保留完整生成参数
- 从某个人物或图片集训练 LoRA 并管理训练运行

## 场景标签

`语义搜索` `人脸识别` `图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L13: PixlStash is an image library for photographers and creators. It searches,
> L57: - Every model runs on your own hardware: the CPU, an NVIDIA GPU (CUDA), the
> L204: - A REST API, and `pixlstash-mcp` for AI agents (below).

## 星数曲线

```mermaid
xychart-beta
    title "Pikselkroken/pixlstash 星数(近 16 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 139 --> 170
    line [141, 145, 149, 150, 152, 153, 155, 156, 158, 160, 162, 163, 165, 166, 168, 167]
```

2026-11-21 141 → 2026-12-20 167（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 low · 依据 README sha `8d1db0910f0d` · [字段定义](../../DATASET.md)*
