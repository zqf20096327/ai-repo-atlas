# rookiestar28/ComfyUI-Sigmax

⭐ 15 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/rookiestar28/ComfyUI-Sigmax) · 个人维护

**为 ComfyUI 提供模型感知 sigma 调度与采样兼容校验的节点包**

面向 ComfyUI 自定义采样的 custom_nodes 扩展：内置 26 个命名空间节点，为 Krea 2、Z-Image、FLUX.1-schnell、Qwen Image、SD3、AuraFlow、Lumina、HunyuanImage、MiniMax H3、Wan、LTX 等模型家族构建 SIGMAS 调度表，支持调度切片、拼接、重采样、检查点头部检查与版本化指纹以复现工作流。不替代采样器、不下载模型、无 ComfyUI 之外的强制第三方依赖；需 Python 3.10+ 与 ComfyUI 0.29.0+。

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

- 26 个命名空间节点覆盖调度构建、选择、检查、比较与编辑
- 支持 Krea 2/Z-Image/Qwen Image/SD3/MiniMax H3/Wan 等模型家族的显式调度配置
- 版本化调度信息与指纹用于可复现工作流
- 除 ComfyUI 自带库外无强制第三方运行时依赖

## 适用场景

- 在 ComfyUI 自定义采样中使用特定模型家族的官方 sigma 调度
- 构建带显式变体选择的 Turbo/RAW 工作流
- 需要可复现、带指纹校验的调度配置

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L37: - Twenty-six namespaced nodes for schedule construction, model-aware selection, inspection, comparison, editing, ch
> L49: Sigmax builds `SIGMAS` for ComfyUI custom sampling. It does not replace the sampler and does not download models.
> L71: Python 3.10 or newer and ComfyUI 0.29.0 or newer are required. Model-specific host requirements and validated versi

## 星数曲线

```mermaid
xychart-beta
    title "rookiestar28/ComfyUI-Sigmax 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-24", "2026-12-31"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-01 14 → 2026-12-31 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `89934af96d9a` · [字段定义](../../DATASET.md)*
