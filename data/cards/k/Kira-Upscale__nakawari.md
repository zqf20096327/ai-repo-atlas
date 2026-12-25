# Kira-Upscale/nakawari

⭐ 4 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Kira-Upscale/nakawari) · 个人维护

**为动画视频做 WebGPU 补帧：24fps 转换为 60fps**

一个基于 WebGPU 的动画补帧（中割り）研究项目，由 GMFSS 衍生并重新训练融合网络，管线包含 FeatureNet、NeuFlow v2 运动估计、MetricNet 遮挡权重与选择性融合。可在浏览器中运行，也提供 Node/native 渲染器（dawn.node/Vulkan）与 Rust 基准应用（ONNX Runtime+TensorRT）。仓库目前是研究实验性质：仅提供代码与训练配方，训练好的权重尚未发布，需自行用 GMFSS/NeuFlow v2 教师权重导出并训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 全部在 GPU 上通过 WebGPU 运行，可浏览器内或原生运行
- 检测静止画面与场景切换，只在差异画面间插帧、不跨剪辑混合
- 选择性融合：仅对不一致的 tile 走融合网络
- 提供 PyTorch 训练、导出、评测工具链

## 适用场景

- 把 24fps 动画片段在浏览器中转换为 60fps 观看
- 离线批量渲染 60fps 视频输出
- 在自备动画片段上训练自己的轻量融合模型

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: It runs entirely on the GPU through **WebGPU**: in the browser (it is the smoothness engine of
> L36:  Pipeline: once per pair, FeatureNet, NeuFlow v2 motion and MetricNet; for each in-between, forward splatting, a RI
> L67: |`tools/nakawari/`|PyTorch side: training (`train.py`), the light fusion (`student.py`), export, evaluation, previe

## 星数曲线

```mermaid
xychart-beta
    title "Kira-Upscale/nakawari 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-23 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7b7c7ff76db6` · [字段定义](../../DATASET.md)*
