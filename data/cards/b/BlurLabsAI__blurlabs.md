# BlurLabsAI/blurlabs

⭐ 73 · Python · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/BlurLabsAI/blurlabs) · [官网](https://www.blurlabs.ai/ram2) · 组织维护

**面向计算成像的通用图像重建基础模型库**

Blur Labs 开源的 Reconstruct Anything Models（RAM）：单一神经网络根据测量数据、成像物理算子与噪声水平重建图像，无需按任务重训练。覆盖去噪、去模糊、超分辨、CT、多线圈 MRI、稀疏视角断层等 2D 成像问题，前向算子基于 DeepInverse 定义。通过 PyPI 安装或源码安装，RAM 2 权重托管在 Hugging Face 且为 gated，需先申请访问并登录后首次使用时下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一模型支持任意 2D 成像重建任务，无需按任务重训练
- RAM 2 报告算子范数、噪声水平与输入范围，可标记超出训练条件的输入
- 提供运动去模糊、卫星去噪、稀疏视角断层、多线圈 MRI 等示例
- max_iter 参数控制构建网络输入的最小二乘迭代次数

## 适用场景

- 对医学影像（MRI、CT）数据做图像重建
- 摄影/显微图像的去噪与去模糊
- 用 DeepInverse 自定义前向算子处理新的成像问题

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: > Foundation models for computational imaging from Blur Labs: one network that reconstructs images from the measurem
> L9: inputs i) the measurements `y`, ii) the acquisition physics `A` and iii) the noise level(s), and returns
> L33: python3 -m pip install blurlabs

## 星数曲线

```mermaid
xychart-beta
    title "BlurLabsAI/blurlabs 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-06", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-28"]
    y-axis "stars" 65 --> 74
    line [66, 68, 69, 70, 71, 72, 73, 73]
```

2026-11-29 66 → 2026-12-28 73（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f36f622ccc5e` · [字段定义](../../DATASET.md)*
