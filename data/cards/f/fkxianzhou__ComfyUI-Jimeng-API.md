# fkxianzhou/ComfyUI-Jimeng-API

⭐ 90 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/fkxianzhou/ComfyUI-Jimeng-API) · 个人维护 · 中文 README

**在 ComfyUI 中调用火山方舟即梦/豆包模型生成图像与视频**

为 ComfyUI 提供火山方舟视觉模型（即梦/豆包）API 节点：图像生成（Seedream 4.0/5.0 Pro/5.5，含透明背景、组图生成）、视频生成（Seedance 2/2.5，支持多模态参考、视频编辑延长、联网搜索增强）及视觉理解（Seed 2.1，多轮对话、深度思考）。支持多 API Key 管理、异步并发提交、配额限制。通过 ComfyUI Manager 或克隆仓库到 custom_nodes 安装，需自行申请火山方舟 API Key；已移除多款下线模型的生成入口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Seedream 5.5 支持透明背景遮罩输出（PNG+Alpha mask）
- Seedance 2.5 支持图片/视频/音频多模态参考与 4K/30 秒生成
- 多 Key 管理与配额上限设置，超限自动停止
- 全部节点支持异步提交与并发生成

## 适用场景

- 在 ComfyUI 工作流中用即梦模型生成图像和视频
- 批量异步生成时控制 API 配额避免超支
- 用 Seed 2.1 对图片/视频做多轮视觉问答

## 场景标签

`图像生成` `视频生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L3: 本项目为 ComfyUI 提供了火山方舟的视觉模型（即梦/豆包） API 节点。用户可以通过这些节点在 ComfyUI 中使用多种图像生成和视频生成功能。
> L5: - 支持 `Seedream 5.5`（含透明背景）和 `Seedance 2.5 Flash`，继续提供 Seedream 4.0 / 5.0 Pro、Seedance 2.0 / Fast / Mini 及 2.5 标准版。

## 星数曲线

```mermaid
xychart-beta
    title "fkxianzhou/ComfyUI-Jimeng-API 星数(近 7 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-06", "2026-11-10", "2026-11-11", "2026-11-18", "2026-11-30"]
    y-axis "stars" 88 --> 92
    line [90, 91, 90, 91, 89, 90, 90]
```

2026-10-28 90 → 2026-11-30 90（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `a60da7d7ce68` · [字段定义](../../DATASET.md)*
