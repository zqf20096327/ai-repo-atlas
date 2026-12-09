# shengdaklp99/ComfyUI-lyw-MA-Loader

⭐ 56 · JavaScript · 推送 2026-12-07 · [GitHub](https://github.com/shengdaklp99/ComfyUI-lyw-MA-Loader) · 个人维护 · 中文 README

**给 ComfyUI 用户的可视化 LoRA 加载与管理工作流节点**

以 ComfyUI 自定义节点形式提供的可视化 LoRA 加载器：LoRA 可分组/堆叠/排序，支持预设快照与收藏、行内权重滑条与触发词，设置随工作流保存。可从出图（PNG/WebP/JPG）或工作流 JSON 导入 LoRA 串，按 SHA256 或文件名抓取 Civitai 预览图、触发词与推荐权重并缓存到本地；支持扫描画布列出缺失模型并给出候选链接、一键修复同名引用，可选与 Lora Manager 通过 sidecar 格式互通。通过 git clone 安装到 custom_nodes，依赖 ComfyUI 自带的 torch/numpy/Pillow。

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

- 从图片或工作流导入 LoRA 串，含 WeiLin LoRA 堆与哈希行图片解析
- 按 SHA256/文件名抓取 Civitai 预览图、触发词与推荐权重并本地缓存
- 模型缺失补全：扫描画布列出缺失模型并给候选链接，支持一键修复引用
- 可选与 Lora Manager 互通，写入内容立即推送同步

## 适用场景

- 在 ComfyUI 里按文件夹和预设组织大量 LoRA 并逐行调权重
- 从别人的出图或工作流反向还原 LoRA 组合
- 批量补全本地模型的 Civitai 预览图与触发词
- 排查工作流中缺失的模型文件并查找下载链接

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: ComfyUI 的独立可视化 LoRA 加载器：把 LoRA 编成群组、管理预设与收藏、抓取 Civitai 预览图与触发词，并可选与 Lora Manager 互通。
> L284: ```bash
> L291: 依赖：ComfyUI 自带的 `torch`、`numpy`、`Pillow` 即可；`opencv-python` 为可选项，仅用于从视频预览提取首帧。

## 星数曲线

```mermaid
xychart-beta
    title "shengdaklp99/ComfyUI-lyw-MA-Loader 星数(近 12 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-07", "2026-12-09"]
    y-axis "stars" 7 --> 60
    line [11, 43, 47, 50, 51, 52, 53, 52, 53, 54, 55, 56]
```

2026-11-16 11 → 2026-12-09 56（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `5f5d285117e2` · [字段定义](../../DATASET.md)*
