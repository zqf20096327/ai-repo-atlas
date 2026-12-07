# BennyDaBall930/comfyui_hyperflow_int8_nodes

⭐ 44 · Python · GPL-3.0 · 推送 2026-11-23 · [GitHub](https://github.com/BennyDaBall930/comfyui_hyperflow_int8_nodes) · 个人维护

**在 ComfyUI 中加载 HyperFlow H3 Flash INT8 模型生成视频**

ComfyUI 自定义节点包，提供 HyperFlow INT8 Loader、HyperFlow LoRA 与 pi-H3 Adapter 三个节点，在 ComfyUI 原生 int8_tensorwise + convrot 内核上运行 fl2va 与 ref2va 两种 INT8 检查点，覆盖文生视频、首帧/首尾帧生视频、参考图生视频，附带九个模板工作流。依赖官方 ComfyUI-HyperFlow-Flash 包，从 Hugging Face 下载权重。README 记录了 RTX 5090 上的耗时与峰值显存数据，并说明 pi-H3 路线的台词输出可靠性下降的测试结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HyperFlow INT8 Loader 节点读取 fl2va 与 ref2va 两种检查点
- HyperFlow LoRA 节点重映射块编号使完整 MiniMax H3 LoRA 可用于剪枝模型
- 九个开箱即用工作流，注册于 Workflow > Browse Templates
- README 提供 RTX 5090 多组耗时与峰值 VRAM 数据

## 适用场景

- 在 ComfyUI 工作流中用 INT8 量化权重生成带音频的视频
- 在 HyperFlow H3 Flash 模型上使用为完整 MiniMax H3 训练的 LoRA
- 用 pi-H3 的 2 步/4 步适配器减少采样步数

## 场景标签

`视频生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L5: Run HyperFlow H3 Flash in ComfyUI on ComfyUI's own INT8
> L24: - **HyperFlow INT8 Loader**, a ComfyUI node that runs both HyperFlow checkpoints: `fl2va` (text, first frame, first
> L63: - A ComfyUI build with native MiniMax-H3 support and the `int8_tensorwise` + `convrot` quantized ops (the

## 星数曲线

```mermaid
xychart-beta
    title "BennyDaBall930/comfyui_hyperflow_int8_nodes 星数(近 16 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-07"]
    y-axis "stars" 0 --> 48
    line [3, 6, 10, 11, 12, 14, 16, 17, 19, 22, 23, 38, 40, 43, 44, 44]
```

2026-11-08 3 → 2026-12-07 44（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `0f6f7e2059b9` · [字段定义](../../DATASET.md)*
