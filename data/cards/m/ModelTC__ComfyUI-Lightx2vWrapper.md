# ModelTC/ComfyUI-Lightx2vWrapper

⭐ 95 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/ModelTC/ComfyUI-Lightx2vWrapper) · 组织维护 · 中文 README

**在 ComfyUI 中接入 LightX2V 推理的自定义节点**

为 ComfyUI 提供的一组 custom nodes，将 LightX2V 的模块化配置与 runner API 封装为 ComfyUI 节点，支持 Wan 2.2 文生/图生视频、SekoTalk、SeedVR2/SwiftVR 视频修复、DA3 MONO 深度估计等工作流。安装方式为 git clone（含 lightx2v 子模块）到 custom_nodes 目录并 pip 安装依赖，模型文件从 Hugging Face 下载放到 ComfyUI/models/lightx2v/。节点管理 GPU runner 常驻与显存卸载，与 ComfyUI 的 model_management 钩子联动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 暴露 LightX2V 模块化配置与 runner API 为 ComfyUI 节点
- 附带可运行工作流示例（Wan 2.2、SekoTalk、SeedVR2、SwiftVR、DA3 MONO）
- GPU runner 常驻与 ComfyUI model_management.free_memory 联动的显存管理
- 支持 LoRA 加载与模型类列表（Wan 2.1/2.2、SekoTalk、Qwen Image、SeedVR2）

## 适用场景

- 在 ComfyUI 中用 Wan 2.2 做文本/图像生成视频
- 视频修复与图像/视频深度估计工作流
- 加载 LoRA 与量化/显存优化配置进行推理

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L8: ComfyUI custom nodes for LightX2V. The
> L14: ## Supported workflows
> L34: Clone the repository with its LightX2V submodule into ComfyUI's

## 星数曲线

```mermaid
xychart-beta
    title "ModelTC/ComfyUI-Lightx2vWrapper 星数(近 4 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-11-06", "2026-11-28"]
    y-axis "stars" 94 --> 97
    line [95, 96, 95, 95]
```

2026-10-26 95 → 2026-11-28 95（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `44806923b679` · [字段定义](../../DATASET.md)*
