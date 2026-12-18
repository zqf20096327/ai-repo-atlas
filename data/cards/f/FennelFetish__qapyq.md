# FennelFetish/qapyq

⭐ 166 · Python · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/FennelFetish/qapyq) · 个人维护

**大型图像/视频数据集的 AI 辅助整理工具，服务 LoRA 训练**

基于 Qt 的桌面应用，为扩散模型/LoRA 训练数据准备提供一站式流程：媒体浏览、图像与掩码编辑、手动与自动打标（支持 grounding 与多轮对话模板）、批量处理与统计过滤。AI 部分通过独立推理子进程在本地或经 SSH 在远程机器上运行多种打标、描述、分割、放大、嵌入模型，支持 GPU 加速、CPU offload 与 NF4/INT8 量化。可仅安装 GUI 而不带 AI 组件，也可在无头服务器上仅装推理后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 JoyTag、Florence-2、Qwen-VL、JoyCaption 等多种打标/描述/分割模型架构
- 本地及多台远程机器 SSH 推理，独立子进程隔离崩溃并完全清理 VRAM
- 批量打标、裁剪、掩码与缩放，含宏录制与规则化标签变换
- 安装时可选择纯 GUI（不含 AI 组件）或仅推理后端

## 适用场景

- 为 LoRA/扩散模型训练批量生成图像打标与掩码
- 裁剪、缩放、分割处理训练用图像和视频
- 按语义提示对大型数据集排序与筛选子集

## 场景标签

`图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: **AI-assisted media curator for large image/video datasets. Streamlined captioning, cropping, masking for LoRA/diffu
> L76:  - Support for state-of-the-art captioning and masking models
> L145: 2. Run `setup.sh` on Linux, `setup.bat` on Windows.

## 星数曲线

```mermaid
xychart-beta
    title "FennelFetish/qapyq 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-12-03", "2026-12-18"]
    y-axis "stars" 162 --> 167
    line [163, 164, 166, 166]
```

2026-11-19 163 → 2026-12-18 166（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7664fdb22b20` · [字段定义](../../DATASET.md)*
