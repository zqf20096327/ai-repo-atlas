# Talmaj/onnx2pytorch

⭐ 353 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Talmaj/onnx2pytorch) · [官网](https://pypi.org/project/onnx2pytorch/) · 个人维护

**将 ONNX 模型转换为 PyTorch 模型的转换库**

自 2021 年发布于 PyPI 的 ONNX→PyTorch 转换工具，为 ONNX 1.23.2 默认域全部 203 个算子提供显式转换器，每个均针对 onnxruntime 做测试。用户提供 onnx.load 加载的模型，经 ConvertModel 得到 PyTorch 模型；自定义域算子可通过 custom_ops 注册 Python 函数实现，未注册的自定义算子抛出 NotImplementedError；内置算子可被同名键覆盖并给出警告，还可开启 debug=True 与 onnxruntime 对照验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 ONNX 1.23.2 默认域全部 203 个算子
- 每个算子转换器均与 onnxruntime 对照测试
- custom_ops 机制支持注册自定义域算子
- debug 模式可与 onnxruntime 运行结果核对

## 适用场景

- 把 ONNX 格式的训练/推理模型转成 PyTorch 模型继续开发
- 迁移模型到 PyTorch 生态做后续修改
- 为自有自定义算子编写转换逻辑

## 场景标签

 · 领域:深度学习/模型转换工具

## 证据(README 行号)

> L1: # onnx2pytorch - ONNX to PyTorch converter
> L8: A mature, maintained converter from ONNX to PyTorch, on PyPI since 2021. It supports the full ONNX operator set: all
> L19: pytorch_model = ConvertModel(onnx_model)

## 星数曲线

```mermaid
xychart-beta
    title "Talmaj/onnx2pytorch 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-25"]
    y-axis "stars" 352 --> 354
    line [353, 353]
```

2026-12-20 353 → 2026-12-25 353（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a2833eb88e8e` · [字段定义](../../DATASET.md)*
