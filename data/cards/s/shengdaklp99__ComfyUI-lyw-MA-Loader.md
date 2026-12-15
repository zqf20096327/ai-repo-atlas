# shengdaklp99/ComfyUI-lyw-MA-Loader

⭐ 59 · JavaScript · 推送 2026-12-13 · [GitHub](https://github.com/shengdaklp99/ComfyUI-lyw-MA-Loader) · 个人维护 · 中文 README

**ComfyUI 的可视化 LoRA 加载器节点：分组管理与导入 LoRA**

以 ComfyUI 自定义节点形式提供的可视化 LoRA 加载器：把 LoRA 编成群组与文件夹、保存预设与收藏、行内滑条调权重，权重/备注/触发词随工作流保存。支持从出图（PNG/WebP/JPG）或工作流 JSON 拖入解析 LoRA 串，按 SHA256 或文件名向 Civitai 抓取预览图与触发词，提供模型缺失补全与一键修复引用，并可选与 Lora Manager 互通。通过 git clone 到 custom_nodes 安装，依赖 ComfyUI 自带的 torch/numpy/Pillow。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从图片或工作流导入 LoRA 串，本地缺失时给出候选链接
- 按 SHA256/文件名抓取 Civitai 预览图、触发词与推荐权重
- 群组/预设/收藏、链式输出与模型缺失补全
- 可选与 Lora Manager 同步预览、标题与触发词

## 适用场景

- 在 ComfyUI 工作流里可视化管理多组 LoRA 与权重
- 从已有出图反查并还原 LoRA 配置
- 批量补全本地模型的 Civitai 信息与预览图

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: ComfyUI 的独立可视化 LoRA 加载器：把 LoRA 编成群组、管理预设与收藏、抓取 Civitai 预览图与触发词，并可选与 Lora Manager 互通。
> L178: 每一行包含缩略图、权重滑条、备注输入、触发词按钮和启用开关。点击整行即可决定它是否参与加载，停用后整行变暗。权重、备注和触发词都会存进工作流，所以每个画布各自独立。
> L297: 重启 ComfyUI，节点位于 **✨ Magic Assistant → lyw-MA加载器**。

## 星数曲线

```mermaid
xychart-beta
    title "shengdaklp99/ComfyUI-lyw-MA-Loader 星数(近 15 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15"]
    y-axis "stars" 7 --> 63
    line [11, 43, 47, 50, 51, 52, 53, 52, 53, 54, 55, 56, 57, 59, 59]
```

2026-11-16 11 → 2026-12-15 59（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `60499c44b04c` · [字段定义](../../DATASET.md)*
