# lanpa/tensorboardX

⭐ 8,007 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/lanpa/tensorboardX) · [官网](https://tensorboardx.readthedocs.io/en/latest/tensorboard.html) · 个人维护

**给 PyTorch 等框架训练写 TensorBoard 事件的记录库**

tensorboardX 是一个以简单函数调用写入 TensorBoard 事件文件的 Python 库，面向使用 PyTorch（以及 chainer、mxnet、numpy 等框架）的训练过程可视化需求。支持写入 scalar、image、histogram、audio、text、graph、onnx_graph、embedding、pr_curve、mesh、hyper-parameters、video 等多种 summary 类型；add_audio() 需额外安装 soundfile，可选安装 crc32c 加速写入。v2.6.5 已在 Python 3.10–3.13 与 PyTorch 2.6、tensorboard 2.19.0 组合下测试，查看结果需自行启动 TensorBoard。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次函数调用写入 TensorBoard 事件文件
- 支持 13 类 summary：scalar/image/histogram/embedding/onnx_graph 等
- 多框架适用：PyTorch、chainer、mxnet、numpy
- 可选 crc32c 加速，soundfile 提升音频写入速度

## 适用场景

- 训练 PyTorch 模型时记录损失曲线与指标
- 将 embedding、超参数等写入 TensorBoard 查看对比
- 为非 TensorFlow 框架补齐 TensorBoard 可视化链路

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L7: Write TensorBoard events with simple function call.
> L11: * Support `scalar`, `image`, `figure`, `histogram`, `audio`, `text`, `graph`, `onnx_graph`, `embedding`, `pr_curve`
> L18: `pip install tensorboardX`

## 星数曲线

```mermaid
xychart-beta
    title "lanpa/tensorboardX 星数(近 14 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28"]
    y-axis "stars" 7999 --> 8010
    line [8001, 8000, 8001, 8003, 8004, 8006, 8007, 8006, 8007, 8009, 8008, 8006, 8007, 8007]
```

2026-11-29 8,001 → 2026-12-28 8,007（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `422ab0d09242` · [字段定义](../../DATASET.md)*
