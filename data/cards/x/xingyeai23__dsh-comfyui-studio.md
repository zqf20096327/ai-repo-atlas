# xingyeai23/dsh-comfyui-studio

⭐ 3 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/xingyeai23/dsh-comfyui-studio) · [官网](https://www.npmjs.com/package/dsh-comfyui-studio) · 个人维护 · 中文 README

**在 DeepSeek Harness 侧栏直接操作 ComfyUI 出图的插件**

该插件把 ComfyUI 工作台收进 DeepSeek Harness 的左侧栏面板：选择已保存工作流、填写提示词、提交生成、查看队列与结果，全程不切换窗口。提供图生图上传、LoRA 强度快捷编辑、内置节点编辑画布、原生 ComfyUI 网页内嵌、全屏图片预览与显存/队列状态卡片。通过 WebSocket 获取实时预览，转换前端图为 /prompt API 图提交。依赖 ComfyUI 服务端接口（/system_stats、/object_info 等），需先启动 ComfyUI 实例，MIT 许可。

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

- 一个面板完成选工作流、写提示词、生成、放大预览与 LoRA 强度调整
- 内置节点编辑器与原生 ComfyUI 画布切换，支持保存回 workflows/
- AI 提示词转写按 checkpoint 判断标签模型或自然语言模型，支持中文参考翻译
- 缺 checkpoint/VAE/LoRA 时给出具体文件名与目标目录并禁用生成

## 适用场景

- 在 DSH 里跑 SDXL / NoobAI / Flux 日常出图
- 生成期间并发排队任务并查看实时进度
- 不打开画布快速调整 LoRA 模型与 CLIP 强度

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L15: 这是一个把 ComfyUI 工作台搬进 DeepSeek Harness 的插件：在一个侧栏面板里完成挑工作流、写提示词、生成、看结果、调 LoRA 和改节点。
> L21: - **一个面板完成生成**：从已保存的图片工作流里下拉选一个，写提示词，生成，看结果。
> L33: - **AI 提示词转写**：按 checkpoint 自动判断标签模型或自然语言模型；中文参考一键翻译。

## 星数曲线

```mermaid
xychart-beta
    title "xingyeai23/dsh-comfyui-studio 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ed2092e181a2` · [字段定义](../../DATASET.md)*
