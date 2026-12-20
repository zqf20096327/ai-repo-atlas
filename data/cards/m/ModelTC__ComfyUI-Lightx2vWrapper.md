# ModelTC/ComfyUI-Lightx2vWrapper

⭐ 94 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/ModelTC/ComfyUI-Lightx2vWrapper) · 组织维护 · 中文 README

**在 ComfyUI 中运行 LightX2V 视频/音频生成模型的封装节点**

为 ComfyUI 提供接入 LightX2V 模块化配置与 runner API 的自定义节点集合，以文件输入与输出预览衔接 ComfyUI 工作流。支持 Wan 2.2 文/图生视频、SekoTalk 单人/多人说话视频、MiniMax-H3 因果 FP8 音视频生成、SeedVR2/SwiftVR 视频修复与 DA3 MONO 深度估计等示例工作流。安装需 git clone 仓库及 LightX2V 子模块并 pip 安装两组依赖，模型文件需从 Hugging Face 下载放到 ComfyUI 模型目录；切换模型会释放并重建 GPU runner。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装 LightX2V 的模块化配置与 runner API 为 ComfyUI 节点
- 支持 Wan 2.1/2.2、MiniMax-H3 Causal、SekoTalk、Qwen Image、SeedVR2 等模型类
- 节点组覆盖配置组合、推理、说话输入、视频修复、深度估计与 LoRA 加载
- 与 ComfyUI 显存管理联动，避免驻留模型内存累积

## 适用场景

- 在 ComfyUI 中做文本/图片到视频生成
- 基于音频参考生成说话视频
- 视频修复与相对深度估计流程

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L8: ComfyUI custom nodes for LightX2V. The
> L9: wrapper exposes LightX2V's modular configuration and runner APIs, together
> L107: The inference node currently accepts the model classes exposed by

## 星数曲线

```mermaid
xychart-beta
    title "ModelTC/ComfyUI-Lightx2vWrapper 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-18", "2026-12-20"]
    y-axis "stars" 93 --> 96
    line [95, 94, 94]
```

2026-11-21 95 → 2026-12-20 94（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `03e8bca5982c` · [字段定义](../../DATASET.md)*
