# AjjMC/ajjnn

⭐ 15 · mcfunction · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/AjjMC/ajjnn) · 个人维护

**让 MC 地图制作者在游戏内部署神经网络推理的 datapack**

一个 Minecraft 数据包形式的神经网络部署库：地图制作者可将任意宽深的网络部署到游戏内做动态推理，无需修改文件。配套 Python 脚本 convert.py 将 torch.nn.Sequential 训练的 PyTorch 模型转为独立 mcfunction 文件加载进游戏。目前仅实现 Linear 层及 ReLU、HardSigmoid 激活函数，输入特征数与网络宽度上限 784，深度无限制；参数精度取三位小数。内置 EMNIST 手写字符分类演示与可绘制画布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 PyTorch (torch.nn.Sequential) 模型转换为 mcfunction 文件加载进 Minecraft
- 游戏内动态执行前向推理，通过 SNBT 数据存储读写输入输出
- 限制：仅支持 Linear 层与 ReLU/HardSigmoid，宽度与输入特征数≤784，深度不限
- 附带 EMNIST 手写字符分类演示（10/27/47 类）与 raycasting 绘制画布

## 适用场景

- 在 Minecraft 地图中加入手写字符识别等神经网络功能
- 将训练好的简单 PyTorch 分类模型搬到游戏内运行
- 制作需要模型实时推理反馈的互动地图机制

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: This datapack allows mapmakers to deploy neural networks of arbitrary widths and depths in Minecraft. It functions 
> L24: |``/function ajjnn:__forward``|Performs forward pass|
> L43: The datapack is limited to neural networks trained in PyTorch using ``torch.nn.Sequential``. At the moment, the ``t

## 星数曲线

```mermaid
xychart-beta
    title "AjjMC/ajjnn 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-02 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1d07e7eac942` · [字段定义](../../DATASET.md)*
