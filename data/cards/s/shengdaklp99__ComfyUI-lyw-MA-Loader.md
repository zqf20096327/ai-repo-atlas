# shengdaklp99/ComfyUI-lyw-MA-Loader

⭐ 55 · JavaScript · 推送 2026-12-06 · [GitHub](https://github.com/shengdaklp99/ComfyUI-lyw-MA-Loader) · 个人维护 · 中文 README

**ComfyUI 可视化 LoRA 加载器：分组、预设与 Civitai 信息管理**

ComfyUI 自定义节点，提供可视化 LoRA 管理：按群组/文件夹组织 LoRA、权重滑条与启用开关、预设与收藏快照、从出图或工作流 JSON 导入 LoRA 串（含 WeiLin 堆兼容）、按 SHA256 或文件名抓取 Civitai 预览图与触发词、模型缺失补全与一键修复引用、链式输出只打一次补丁。可选与 Lora Manager 互通同步元数据。安装方式为 git clone 到 custom_nodes，依赖 ComfyUI 自带 torch/numpy/Pillow，opencv-python 可选。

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

- LoRA 群组/文件夹、拖拽排序、忽略群组与预设收藏
- 从 PNG/WebP/JPG 或工作流 JSON 自动解析 LoRA 串
- Civitai 触发词与预览抓取，含限流暂停与缺失候选推荐
- 模型缺失补全：扫描画布列出缺失模型并给候选链接

## 适用场景

- 在 ComfyUI 画布上可视化管理大量 LoRA 的加载与权重
- 拿到别人的出图后还原 LoRA 组合与采样参数
- 批量补全本地模型的 Civitai 预览图和触发词
- 多人协作时快速定位工作流缺失的模型文件

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: ComfyUI 的独立可视化 LoRA 加载器：把 LoRA 编成群组、管理预设与收藏、抓取 Civitai 预览图与触发词，并可选与 Lora Manager 互通。
> L285: cd ComfyUI/custom_nodes

## 星数曲线

```mermaid
xychart-beta
    title "shengdaklp99/ComfyUI-lyw-MA-Loader 星数(近 11 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-07"]
    y-axis "stars" 7 --> 59
    line [11, 43, 47, 50, 51, 52, 53, 52, 53, 54, 55]
```

2026-11-16 11 → 2026-12-07 55（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `25fc5ffbc54c` · [字段定义](../../DATASET.md)*
