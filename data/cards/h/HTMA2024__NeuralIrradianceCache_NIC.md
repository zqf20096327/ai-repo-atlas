# HTMA2024/NeuralIrradianceCache_NIC

⭐ 10 · C# · 推送 2026-03-07 · [GitHub](https://github.com/HTMA2024/NeuralIrradianceCache_NIC) · 个人维护

**为 Unity URP 提供基于神经网络缓存的实时全局光照**

在 Unity URP 中运行的实时全局光照系统：离线烘焙表面辐照度数据，训练轻量神经网络学习 f(position, normal)→irradiance 映射，运行时通过 GPU compute shader 推理替代多弹射路径追踪。支持三种位置编码（Instant NGP 式多分辨率哈希、Tri-Plane 网格、NeRF 式频率编码），另提供 SH Probe 管线（L0-L1 球谐探针、12D 系数、法线感知重建）。训练为纯 PyTorch 实现（另有 tcnn 加速版），含 Unity Editor 内完整烘焙工作流、批量训练脚本与批量截图对比工具。要求 DXR GPU 与 CUDA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种位置编码方案及批量网格搜索训练（99 组参数组合）
- Unity Editor 内完整烘焙流程：Sample→Bake→Export→Train→Load→Inference
- SH Probe 管线：体素化球谐探针烘焙与方向感知间接光重建
- 权重文件自动检测编码类型并切换推理 shader

## 适用场景

- Unity URP 场景中实现无路径追踪开销的实时全局光照
- 对比不同神经编码方案在烘焙质量与推理速度上的表现
- 为静态场景离线烘焙 SH 探针获得方向性间接光

## 场景标签

 · 领域:计算机图形学/游戏渲染

## 证据(README 行号)

> L3: A real-time global illumination system based on neural irradiance caching, running on Unity URP (Universal Render Pi
> L11: - Three positional encoding schemes: Multi-Resolution Hash Encoding (Instant NGP), Tri-Plane Grid Encoding, Frequen

## 星数曲线

```mermaid
xychart-beta
    title "HTMA2024/NeuralIrradianceCache_NIC 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `6698f9d7e1a4` · [字段定义](../../DATASET.md)*
