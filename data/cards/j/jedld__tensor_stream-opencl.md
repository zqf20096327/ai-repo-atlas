# jedld/tensor_stream-opencl

⭐ 27 · Ruby · MIT · 推送 2026-12-06 · [GitHub](https://github.com/jedld/tensor_stream-opencl) · 个人维护

**TensorStream 的 OpenCL 后端：Ruby 机器学习计算加速到 CPU/GPU**

为 Ruby 机器学习库 TensorStream 提供 OpenCL 计算后端的 gem。引入后 TensorStream 自动选择 OpenCL 设备执行计算，支持查询可用 OpenCL 设备、通过 ts.device 指定算子放置的设备。要求 tensor_stream >= 1.3，在 Ruby 3.1–3.4 上测试；变量存储在宿主侧，值按算子传入 GPU 缓冲，GPU 常驻变量存储仍在规划中；eager execution 始终走 ruby evaluator。安装需系统先装好 OpenCL 驱动，无 GPU 时可用 POCL 软件设备开发验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 引入 gem 后 TensorStream 自动选择 OpenCL 设备执行计算
- 提供 query_supported_devices 查询与 ts.device 设备放置控制
- CI 使用 POCL 软件 OpenCL 设备，无需 GPU 即可开发验证
- 支持 numo-narray 快速路径，变量值按算子跨到 GPU 缓冲

## 适用场景

- 为 TensorStream 计算图启用 GPU/CPU 异构加速
- 在没有 GPU 的开发环境中用 POCL 软件设备运行测试
- 按需将部分算子放置到指定 OpenCL 设备上

## 场景标签

 · 领域:机器学习/计算加速

## 证据(README 行号)

> L5: This gem provides an OpenCL backend for TensorStream (https://github.com/jedld/tensor_stream). OpenCL is an open sta
> L6: that allows running compute applications on heterogenous platforms like CPUs and GPUs. For certain neural network im
> L40: If using a Gemfile or a framework like rails, simply including this gem will allow tensor_stream to automatically s

## 星数曲线

```mermaid
xychart-beta
    title "jedld/tensor_stream-opencl 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-11"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-12-07 27 → 2026-12-11 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `729e63a0f399` · [字段定义](../../DATASET.md)*
