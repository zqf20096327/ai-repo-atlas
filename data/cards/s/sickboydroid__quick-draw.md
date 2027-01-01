# sickboydroid/quick-draw

⭐ 14 · Python · 推送 2026-12-25 · [GitHub](https://github.com/sickboydroid/quick-draw) · [官网](https://sickboydroid.github.io/quick-draw/) · 个人维护

**浏览器端实时涂鸦识别演示：手绘草图即时分类**

基于 Google Quick, Draw! 数据集（64×64 灰度图）的涂鸦分类项目，提供 11/20/200/345 类四组 CNN 模型，浏览器端通过 TensorFlow.js 与 WebAssembly 在设备本地推理，权重以 16 位紧凑格式下载后转回 float32。README 覆盖数据下载（venv + pip + Python 脚本）、训练（train.py 三参数配置或 notebook，保留最高验证准确率检查点）、本地演示（导出模型后 http.server 运行）与已发布检查点说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器端 TensorFlow.js + WebAssembly 设备本地推理
- 四组按类别数划分的 CNN 模型可选（11/20/200/345 类）
- 提供数据下载与训练脚本，自动保留最高验证准确率检查点
- GitHub Pages 自动导出发布检查点

## 适用场景

- 在浏览器中实时体验神经网络识别手绘涂鸦
- 本地训练自定义类别数与样本量的涂鸦分类模型
- 浏览 345 类涂鸦数据集的示例图库

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: Draw a sketch and watch a neural network guess what it is in real time.
> L11: The browser demo runs inference on the device using TensorFlow.js and WebAssembly. It downloads compact 16-bit brow

## 星数曲线

```mermaid
xychart-beta
    title "sickboydroid/quick-draw 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-23", "2027-01-01"]
    y-axis "stars" 3 --> 15
    line [4, 13, 14, 14]
```

2026-12-20 4 → 2027-01-01 14（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `26ab89acca22` · [字段定义](../../DATASET.md)*
