# shengdaklp99/ComfyUI-lyw-MA-Loader

⭐ 54 · JavaScript · 推送 2026-11-30 · [GitHub](https://github.com/shengdaklp99/ComfyUI-lyw-MA-Loader) · 个人维护 · 中文 README

**ComfyUI 的可视化 LoRA 加载节点：分组、预设与元数据管理**

面向 ComfyUI 的独立自定义节点，将 LoRA 组织为分组与预设，提供缩略图列表、权重滑块、触发词按钮与启用开关；通过 SHA256 或文件名匹配从 Civitai 拉取预览图与触发词，结果保存为模型文件旁的 txt/json sidecar；可选与 Lora Manager 双向同步。支持拖拽排序、多选批量操作、按 (path,weight) 缓存 LoRA 张量。需已有 ComfyUI 环境，通过 git clone 到 custom_nodes 安装，界面随系统语言显示中英文。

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

- 分组/预设/收藏夹管理与拖拽排序
- Civitai 元数据批量抓取（SHA256 优先、文件名匹配回退）
- 可选 Lora Manager 集成，sidecar 数据双向同步
- LoRA 张量按 (path,weight) 缓存并在运行后释放

## 适用场景

- 在 ComfyUI 工作流中管理大量 LoRA 的加载与权重
- 批量补齐本地 LoRA 的 Civitai 预览与触发词
- 用预设快照在不同画布间复用 LoRA 组合

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: A standalone, visual LoRA loader node for ComfyUI — organize LoRAs into groups, manage presets and favorites, fetch 
> L203: ```bash
> L210: Requirements: ComfyUI with its bundled `torch`, `numpy` and `Pillow`. `opencv-python` is optional and only used to

## 星数曲线

```mermaid
xychart-beta
    title "shengdaklp99/ComfyUI-lyw-MA-Loader 星数(近 11 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02"]
    y-axis "stars" 7 --> 58
    line [11, 43, 47, 50, 51, 52, 53, 52, 53, 54, 54]
```

2026-11-16 11 → 2026-12-02 54（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e7d1489f104c` · [字段定义](../../DATASET.md)*
