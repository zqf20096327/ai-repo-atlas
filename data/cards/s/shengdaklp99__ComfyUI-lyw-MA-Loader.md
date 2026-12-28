# shengdaklp99/ComfyUI-lyw-MA-Loader

⭐ 62 · JavaScript · 推送 2026-12-27 · [GitHub](https://github.com/shengdaklp99/ComfyUI-lyw-MA-Loader) · 个人维护 · 中文 README

**给 ComfyUI 用户的可视化 LoRA 加载与管理插件**

作为 ComfyUI 自定义节点运行：把 LoRA 以缩略图列表形式编组、堆叠，权重与触发词随工作流保存；支持从出图或工作流 JSON 导入 LoRA 串，缺失时按文件名匹配本地目录并给出 Civitai 候选。内置按 SHA256/文件名抓取 Civitai 预览图与触发词、模型缺失补全、路径重匹配、多站源画廊节点等，可选与 Lora Manager 互通。安装方式为 git clone 到 custom_nodes 后重启 ComfyUI。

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

- 可视化 LoRA 列表：群组、预设、收藏、权重滑条与触发词按钮，随工作流保存
- 从 PNG/WebP/JPG 图片或工作流 JSON 导入 LoRA 串并本地匹配缺失文件
- 按 SHA256/文件名抓取 Civitai 预览图与触发词，支持模型缺失补全与一键修复引用
- 内置 Danbooru/Gelbooru/Civitai/P站 多站源画廊节点，可选与 Lora Manager 同步

## 适用场景

- 在 ComfyUI 工作流中分组管理大量 LoRA 并一键启停
- 从别人分享的出图或工作流还原所需的 LoRA 组合与权重
- 批量补全本地 LoRA/底模的预览图、触发词与推荐权重
- 换机器或挪动模型目录后自动重匹配失效的 LoRA 路径

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: ComfyUI 的独立可视化 LoRA 加载器：把 LoRA 编成群组、管理预设与收藏、抓取 Civitai 预览图与触发词，并内置 Danbooru / Gelbooru / Civitai / P站 多站源画廊节点，可选与 Lo
> L398: ## 安装

## 星数曲线

```mermaid
xychart-beta
    title "shengdaklp99/ComfyUI-lyw-MA-Loader 星数(近 10 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-28"]
    y-axis "stars" 52 --> 63
    line [53, 54, 55, 56, 57, 59, 60, 61, 62, 62]
```

2026-11-29 53 → 2026-12-28 62（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `baef79cacb77` · [字段定义](../../DATASET.md)*
