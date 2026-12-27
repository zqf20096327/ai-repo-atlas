# Devildonia/HaDeS-MOSS-Suite

⭐ 19 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Devildonia/HaDeS-MOSS-Suite) · 个人维护

**面向 MOSS-Image 模型的 ComfyUI 节点套件**

为 ComfyUI 提供针对 MOSS-Image 模型族的节点集合，覆盖从首次出图到自行合并模型：布局编辑、面部细节修复、提示词库与保存、LoRA 提取/合并/缩放、多模型合并（TIES/DARE/Model Stock/SLERP）、量化保存（int8 ConvRot/HMS）与对比采样等约 20 余个节点，附带可从 ComfyUI 模板浏览器打开的示例工作流与 YouTube 教程。安装走 ComfyUI-Manager 或 git clone，无额外依赖，需支持 MOSS-Image 的 ComfyUI 与官方权重文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个节点即可出图，常用设置折叠收起
- Face Detailer 用 MOSS-Image 自带文本编码器定位并重绘，不依赖 YOLO/SAM
- LoRA 与模型合并工具：LoRA Extractor、TIES/DARE/SLERP 多模型合并
- 对比与校验节点：四模型对比采样、盲测对比表、文本核对与遥测

## 适用场景

- 在 ComfyUI 中用 MOSS-Image 生成海报、漫画页、游戏素材等工作流
- 合并、量化并发布自己的 MOSS-Image 派生模型
- 用 Turbo LoRA 在 8 步内采样出图
- 管理、搜索和复用提示词及出图配方

## 场景标签

`图像生成` `模型量化` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: **ComfyUI nodes for the MOSS-Image model family: from your first image to your own merged model.**
> L15: - **Everything in one pack:** prompts, layouts, faces, inpainting, LoRAs, merging, comparing and saving, with no ex

## 星数曲线

```mermaid
xychart-beta
    title "Devildonia/HaDeS-MOSS-Suite 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-10", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 11 --> 20
    line [12, 13, 14, 16, 17, 18, 19, 19]
```

2026-11-28 12 → 2026-12-27 19（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `11f9adccaf40` · [字段定义](../../DATASET.md)*
