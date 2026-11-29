# fkxianzhou/ComfyUI-Jimeng-API

⭐ 90 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/fkxianzhou/ComfyUI-Jimeng-API) · 个人维护 · 中文 README

**ComfyUI 节点插件：接入火山方舟即梦/豆包模型生成图像与视频**

为 ComfyUI 提供火山方舟视觉模型 API 节点，覆盖图像生成（Seedream 4.0/5.0 Pro/5.5）、视频生成（Seedance 2.0/2.5 系列）与视觉理解（Seed 2.1/2.0）。关键机制：api_keys.json 多 Key 管理与节点内切换、任务异步提交与并发生成、配额上限设置防超支。最低支持 ComfyUI 0.25.1，Classic Canvas 与 Nodes 2.0 前端均受支持。通过 git clone 到 custom_nodes 目录或 ComfyUI Manager 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Key 管理与节点内灵活切换
- 异步提交与并发生成，不阻塞队列
- 图像透明背景遮罩输出（Seedream 5.5）
- 视频多模态参考、编辑/延长与联网搜索增强

## 适用场景

- 在 ComfyUI 工作流中调用即梦模型生成图像
- 生成多模态参考视频并管理生成任务历史
- 用豆包视觉理解模型对图片/视频做多轮问答

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: 本项目为 ComfyUI 提供了火山方舟的视觉模型（即梦/豆包） API 节点。用户可以通过这些节点在 ComfyUI 中使用多种图像生成和视频生成功能。
> L5: - 支持 `Seedream 5.5`（含透明背景）和 `Seedance 2.5 Flash`，继续提供 Seedream 4.0 / 5.0 Pro、Seedance 2.0 / Fast / Mini 及 2.5 标准版。

## 星数曲线

```mermaid
xychart-beta
    title "fkxianzhou/ComfyUI-Jimeng-API 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-06", "2026-11-10", "2026-11-11", "2026-11-18", "2026-11-29"]
    y-axis "stars" 88 --> 92
    line [90, 91, 90, 91, 89, 90, 90]
```

2026-10-27 90 → 2026-11-29 90（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `fe514edc5c1c` · [字段定义](../../DATASET.md)*
