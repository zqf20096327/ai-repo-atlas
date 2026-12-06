# beautifulrem/forge-neo-remi

⭐ 2,418 · Python · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/beautifulrem/forge-neo-remi) · 个人维护 · 中文 README

**本地图像生成工作台：为 DiT 模型提供队列式 React 界面**

Forge Neo 的下游分支，沿袭 Forge 与 AUTOMATIC1111 WebUI 的生成引擎、模型目录与 /sdapi/v1 API，用 FastAPI 服务与 React 前端替换 Gradio。任务经磁盘队列持久化，重启后保留历史与待办。支持 Anima、Qwen-Image、FLUX 系列、SD3.5 等模型家族，提供队列流水线、img2img 编辑器、提示词工具与版本化扩展 API。需 Git、Python 3.13、Node.js 与 NVIDIA GPU 或 Apple Silicon；Gradio 扩展需移植后才可加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 磁盘持久化任务队列：排序、暂停、编辑、流水线串联多步骤作业
- 支持 Anima/Qwen-Image/FLUX/SD3.5 等多家族模型，含 GGUF、FP8、NVFP4、SVDQuant 格式与加速选项
- 保留 /sdapi/v1 兼容 API，并新增 REST /api/v2 与 WebSocket 接口
- 提供版本化扩展 API（remi.ui v1）与 ADetailer、ControlNet 等内置扩展

## 适用场景

- 本地搭建带持久化队列的图像生成工作台
- 在 Apple Silicon Mac 上运行扩散模型生成图片
- 通过流水线把提示词扩写、生成、精修串成一个作业
- 为现有 A1111 模型目录接入新界面（--forge-ref-a1111-home）

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **A Forge Neo–based image generation web UI with a React interface, a persistent job queue, and support for current 
> L14: Forge Neo Remi is a downstream branch of Forge Neo, which itself descends from Forge and the AUTOMATIC1111 WebUI. I

## 星数曲线

```mermaid
xychart-beta
    title "beautifulrem/forge-neo-remi 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 543 --> 2588
    line [713, 1050, 1242, 1538, 1876, 2064, 2096, 2418]
```

2026-11-28 713 → 2026-12-06 2,418（+1,705）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a70dd3203b99` · [字段定义](../../DATASET.md)*
