# shengdaklp99/ComfyUI-lyw-MA-Loader

⭐ 62 · JavaScript · 推送 2026-12-25 · [GitHub](https://github.com/shengdaklp99/ComfyUI-lyw-MA-Loader) · 个人维护 · 中文 README

**ComfyUI 可视化 LoRA 加载器：分组堆叠、预设收藏与图片导入**

ComfyUI 自定义节点，提供可视化 LoRA 管理界面：LoRA 按群组/文件夹组织，支持预设与收藏快照、权重滑条、触发词按钮与启用开关，状态随工作流保存。可从出图（PNG/WebP/JPG）或工作流 JSON 解析 LoRA 串自动填入，抓取 Civitai 预览图、触发词与推荐权重；提供模型缺失补全、路径重匹配、链式输出与中英文界面切换。安装需 git clone 到 custom_nodes 目录并重启 ComfyUI。面向在 ComfyUI 中管理大量 LoRA 模型的用户。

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

- 从图片/工作流导入 LoRA 串并按文件名匹配本地缺失项
- 抓取 Civitai 预览图、触发词与推荐权重，支持批量补全
- 群组/预设/收藏管理与可选 Lora Manager 数据互通
- LoRA 张量按（路径，权重）缓存，停用行不序列化到后端

## 适用场景

- 在 ComfyUI 工作流里可视化管理和堆叠多个 LoRA
- 从他人分享的出图还原 LoRA 配置与提示词
- 换机器或挪动模型目录后自动修复 LoRA 路径引用
- 批量补全本地模型的 Civitai 信息与预览图

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: ComfyUI 的独立可视化 LoRA 加载器：把 LoRA 编成群组、管理预设与收藏、抓取 Civitai 预览图与触发词，并可选与 Lora Manager 互通。
> L385: git clone https://github.com/shengdaklp99/ComfyUI-lyw-MA-Loader.git

## 星数曲线

```mermaid
xychart-beta
    title "shengdaklp99/ComfyUI-lyw-MA-Loader 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-26"]
    y-axis "stars" 51 --> 63
    line [52, 53, 54, 55, 56, 57, 59, 60, 61, 62, 62]
```

2026-11-27 52 → 2026-12-26 62（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d778c66c4b77` · [字段定义](../../DATASET.md)*
