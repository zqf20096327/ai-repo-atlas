# shengdaklp99/ComfyUI-lyw-MA-Loader

⭐ 62 · JavaScript · 推送 2026-12-24 · [GitHub](https://github.com/shengdaklp99/ComfyUI-lyw-MA-Loader) · 个人维护 · 中文 README

**ComfyUI 的可视化 LoRA 加载管理插件**

以 ComfyUI 自定义节点形式提供的 LoRA 管理工具：行内滑条调权重、群组折叠排序、预设与收藏、链式输出；可从出图（PNG/WebP/JPG）或工作流 JSON 导入 LoRA 串，自动抓取 Civitai 预览图与触发词并缓存到本地；提供模型缺失补全、LoRA 路径重匹配与一键修复引用。可选与 Lora Manager 互通复用其 sidecar 数据。通过 git clone 安装到 custom_nodes，依赖 ComfyUI 自带的 torch/numpy/Pillow，opencv-python 为可选依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从图片或工作流导入 LoRA 串，含底模识别与本地缺失查找
- 抓取 Civitai 触发词、推荐权重与预览图并本地缓存
- 模型缺失补全：按底模家族过滤候选，支持一键修复引用
- 中英文界面跟随 ComfyUI 语言设置

## 适用场景

- 在 ComfyUI 里分组管理大量 LoRA 并保存预设
- 从别人分享的出图或工作流还原所用的 LoRA 组合
- 换机器或挪动模型目录后批量修复失效的 LoRA 路径

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: ComfyUI 的独立可视化 LoRA 加载器：把 LoRA 编成群组、管理预设与收藏、抓取 Civitai 预览图与触发词，并可选与 Lora Manager 互通。
> L376: cd ComfyUI/custom_nodes

## 星数曲线

```mermaid
xychart-beta
    title "shengdaklp99/ComfyUI-lyw-MA-Loader 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25"]
    y-axis "stars" 51 --> 63
    line [52, 53, 54, 55, 56, 57, 59, 60, 61, 62, 62]
```

2026-11-26 52 → 2026-12-25 62（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3706be47ca60` · [字段定义](../../DATASET.md)*
