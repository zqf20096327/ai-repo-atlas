# EnragedAntelope/comfyui-stylebook

⭐ 17 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/EnragedAntelope/comfyui-stylebook) · [官网](https://enragedantelope.github.io/comfyui-stylebook/docs/gallery/) · 个人维护

**给 ComfyUI 用户的 800+ 风格提示词条目库，带渲染预览**

以 ComfyUI 自定义节点形式提供的风格参考库：提供 Style/Artist/Modifier/Blend/Sheet 五个节点，内置 800+ 视觉风格（含描述、关键词、负向提示与预览图）、1200+ 艺术家书面描述符与 140+ 修饰词。节点支持 Pick/Random/Cycle 三种模式、标签过滤搜索、种子可复现的随机抽样与画廊式选择界面。零依赖、无网络调用、无 API key，通过 ComfyUI Manager 或 git clone 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个节点：Style、Artist（可叠至五个）、Modifier、Blend、Sheet 批量渲染
- 每条风格附描述、关键词、负向提示与渲染预览图
- 种子独立计分的 Random 机制，跨版本更新保持可复现
- 离线运行：无依赖、无下载、无网络调用、无 API key

## 适用场景

- 为 ComfyUI 图像生成挑选并试看风格，再写入工作流
- 同一主题批量套用多种风格生成对比图（Sheet）
- 在不认识艺术家名字时用描述符获得相近效果

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L34: ## Install
> L43: Restart ComfyUI. The nodes are under `conditioning/stylebook`.
> L94: |Node|What it does|

## 星数曲线

```mermaid
xychart-beta
    title "EnragedAntelope/comfyui-stylebook 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-27"]
    y-axis "stars" 11 --> 18
    line [12, 13, 14, 15, 16, 17, 17]
```

2026-11-28 12 → 2026-12-27 17（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `05901e521a44` · [字段定义](../../DATASET.md)*
