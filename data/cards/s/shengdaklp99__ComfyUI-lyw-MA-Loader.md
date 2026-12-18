# shengdaklp99/ComfyUI-lyw-MA-Loader

⭐ 59 · JavaScript · 推送 2026-12-16 · [GitHub](https://github.com/shengdaklp99/ComfyUI-lyw-MA-Loader) · 个人维护 · 中文 README

**ComfyUI 的可视化 LoRA 加载器：分组管理 LoRA 与触发词**

作为 ComfyUI 自定义节点提供的可视化 LoRA 管理工具：把 LoRA 编成群组、调整权重滑条、保存预设与收藏；支持把出图（PNG/WebP/JPG）或工作流 JSON 拖入自动解析出 LoRA 串；按 SHA256 或文件名到 Civitai 抓取预览图与触发词；提供模型缺失补全、LoRA 路径重匹配和基础模型浏览页。可选与 Lora Manager 互通同步信息。安装方式为 git clone 到 custom_nodes，依赖 ComfyUI 自带的 torch/numpy/Pillow。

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

- 从出图或工作流拖入自动解析并填充 LoRA 串，兼容 WeiLin 堆叠节点
- 按 SHA256/文件名到 Civitai 抓取预览图与触发词，支持限流暂停与来源归类
- 模型缺失补全给出 RED/Civitai 候选，100% 同名可一键修复引用
- 可选与 Lora Manager 复用 sidecar 格式并即时同步

## 适用场景

- 在 ComfyUI 里按群组和预设组织大量 LoRA
- 从别人的出图或工作流快速恢复 LoRA 配置
- 换机器后批量修复工作流中失效的 LoRA 路径

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: ComfyUI 的独立可视化 LoRA 加载器：把 LoRA 编成群组、管理预设与收藏、抓取 Civitai 预览图与触发词，并可选与 Lora Manager 互通。
> L305: ### 与 Lora Manager 互通（可选）
> L348: ## 安装

## 星数曲线

```mermaid
xychart-beta
    title "shengdaklp99/ComfyUI-lyw-MA-Loader 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-18"]
    y-axis "stars" 46 --> 60
    line [47, 50, 51, 52, 53, 52, 53, 54, 55, 56, 57, 59, 59]
```

2026-11-19 47 → 2026-12-18 59（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7a413a968f41` · [字段定义](../../DATASET.md)*
