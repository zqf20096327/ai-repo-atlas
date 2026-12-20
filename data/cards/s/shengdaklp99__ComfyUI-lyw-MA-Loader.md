# shengdaklp99/ComfyUI-lyw-MA-Loader

⭐ 60 · JavaScript · 推送 2026-12-19 · [GitHub](https://github.com/shengdaklp99/ComfyUI-lyw-MA-Loader) · 个人维护 · 中文 README

**ComfyUI 可视化 LoRA 加载器：分组、预设与信息管理**

以 ComfyUI 自定义节点形式提供的可视化 LoRA 加载器：把 LoRA 编成群组、保存预设与收藏、从出图或工作流 JSON 导入 LoRA 串、按 SHA256/文件名抓取 Civitai 预览图与触发词，并提供基础模型浏览、模型缺失补全、LoRA 路径重匹配等功能。可选与 Lora Manager 互通，复用其 sidecar 格式与下载接口。安装方式为 clone 到 ComfyUI 的 custom_nodes 目录，依赖 ComfyUI 自带的 torch/numpy/Pillow，opencv-python 为可选依赖。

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

- 拖入 PNG/WebP/JPG 或工作流 JSON 自动解析 `<lora:名称:权重>` 串
- Civitai 触发词/预览图抓取，支持按 SHA256 与文件名双路径查询并本地缓存
- 模型缺失补全与一键修复引用，候选按底模家族过滤
- 链式输出：整条链末端节点应用 LoRA，模型只打一次补丁

## 适用场景

- 把出图里的 LoRA 组合一键导入当前工作流
- 给本地 LoRA 库批量补全 Civitai 触发词与预览图
- 换机器后自动找回工作流里失效的 LoRA 路径

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: ComfyUI 的独立可视化 LoRA 加载器：把 LoRA 编成群组、管理预设与收藏、抓取 Civitai 预览图与触发词，并可选与 Lora Manager 互通。
> L311: 安装了 Lora Manager 时，复用它的 sidecar 格式和下载接口，两边显示的预览、标题、触发词保持一致；这里写进去的东西（包括基础模型和备注）会**立即推送**给它，不用再等它重扫。未安装则回退到插件自身的爬取，同

## 星数曲线

```mermaid
xychart-beta
    title "shengdaklp99/ComfyUI-lyw-MA-Loader 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-19", "2026-12-20"]
    y-axis "stars" 49 --> 61
    line [50, 51, 52, 53, 52, 53, 54, 55, 56, 57, 59, 60, 60]
```

2026-11-21 50 → 2026-12-20 60（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c0ff656a50c4` · [字段定义](../../DATASET.md)*
