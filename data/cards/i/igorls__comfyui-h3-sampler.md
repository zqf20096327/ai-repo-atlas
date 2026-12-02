# igorls/comfyui-h3-sampler

⭐ 3 · Python · GPL-3.0 · 推送 2026-11-19 · [GitHub](https://github.com/igorls/comfyui-h3-sampler) · [官网](https://igorls.github.io/comfyui-h3-sampler/) · 个人维护

**为 MiniMax H3 图像模型提供写实摄影采样器的 ComfyUI 节点包**

一组 ComfyUI 自定义节点，围绕 MiniMax H3 Image 的 6 步蒸馏噪声网格实现频域分裂再加噪采样：KSampler 节点、T2I 引导节点、分辨率选择节点（可越过 16 MP 上限）以及模块化的 Sampler/Sigmas 节点，支持二次精修。通过 2D FFT 分频，低频锁定 Euler 保持结构与相似度，高频混入新噪声保留毛孔、发丝等细节。安装方式为 clone 到 custom_nodes，要求 ComfyUI ≥ 0.45.0；附带 CPU 可运行的测试套件。GPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 步/8 步两种采样模式及 v1.1 经典配方，基于 H3 蒸馏网格
- 2D FFT 频域分裂：低频锁定 Euler、高频保留细节纹理
- 分辨率选择节点支持 16–64 MP 实用区间，最高 179 MP
- 附带示例工作流与无需 GPU 的 CPU 测试套件

## 适用场景

- 用 MiniMax H3 做写实照片级文字生成图像
- 对现有照片做保持人脸相似度与手部结构的图像编辑
- 生成 16–96 MP 高分辨率人像与风景图像

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: Photographic realism nodes for **MiniMax H3 Image** in ComfyUI (V3 API, zero dependencies beyond ComfyUI):
> L7: - **H3 Realism KSampler** — drop-in KSampler with **Frequency-Split Spectral Re-Noising** (6-step fast mode and 8-st

## 星数曲线

```mermaid
xychart-beta
    title "igorls/comfyui-h3-sampler 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8ad79688e2b2` · [字段定义](../../DATASET.md)*
