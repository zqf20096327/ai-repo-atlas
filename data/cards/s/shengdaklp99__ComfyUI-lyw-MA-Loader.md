# shengdaklp99/ComfyUI-lyw-MA-Loader

⭐ 62 · JavaScript · 推送 2026-12-22 · [GitHub](https://github.com/shengdaklp99/ComfyUI-lyw-MA-Loader) · 个人维护 · 中文 README

**ComfyUI 可视化 LoRA 加载器：分组、预设与信息抓取**

作为 ComfyUI 自定义节点运行的 LoRA 管理工具：提供可视化列表（缩略图、权重滑条、触发词按钮、启用开关）、群组折叠、预设与收藏、从出图或工作流 JSON 导入 LoRA 串、按 SHA256 或文件名向 Civitai 抓取预览图与触发词、模型缺失补全与路径重匹配，并支持链式输出与多语言界面。安装方式为 git clone 到 custom_nodes 后重启 ComfyUI；依赖 ComfyUI 自带的 torch/numpy/Pillow，opencv-python 为可选依赖。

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

- 从 PNG/WebP/JPG 或工作流 JSON 自动解析 LoRA 串（兼容 WeiLin LoRA 堆）
- 按 SHA256/文件名抓取 Civitai 预览图与触发词，支持批量补全与限流暂停
- 模型缺失补全与 LoRA 路径重匹配（忽略大小写、斜杠、扩展名差异）
- 可选与 Lora Manager 互通，即时推送预览、标题与触发词

## 适用场景

- 在 ComfyUI 里分组管理几十个 LoRA 并保存为预设
- 拿到别人的出图后把其中的 LoRA 组合一键导入
- 换机器或挪动 LoRA 目录后修复工作流里的失效路径
- 批量补全本地 LoRA 的预览图与触发词信息

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: ComfyUI 的独立可视化 LoRA 加载器：把 LoRA 编成群组、管理预设与收藏、抓取 Civitai 预览图与触发词，并可选与 Lora Manager 互通。
> L363: ## 安装
> L372: 依赖：ComfyUI 自带的 `torch`、`numpy`、`Pillow` 即可；`opencv-python` 为可选项，仅用于从视频预览提取首帧。

## 星数曲线

```mermaid
xychart-beta
    title "shengdaklp99/ComfyUI-lyw-MA-Loader 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 51 --> 63
    line [52, 53, 52, 53, 54, 55, 56, 57, 59, 60, 61, 62]
```

2026-11-24 52 → 2026-12-23 62（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f637193728f9` · [字段定义](../../DATASET.md)*
