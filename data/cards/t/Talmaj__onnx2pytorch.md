# Talmaj/onnx2pytorch

⭐ 353 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Talmaj/onnx2pytorch) · [官网](https://pypi.org/project/onnx2pytorch/) · 个人维护

**将 ONNX 模型转换为 PyTorch 模型的转换库**

发布于 PyPI 的 ONNX 到 PyTorch 转换器：为 ONNX 1.23.2 默认域的全部 203 个算子提供显式转换器，每个算子均针对 onnxruntime 进行测试。使用方式为加载 ONNX 模型后通过 ConvertModel 类生成 PyTorch 模型。仓库提供算子覆盖清单文档、requirements 依赖安装方式，以及基于 pytest/tox 的测试流程与预训练模型测试样本下载脚本。macOS 上运行较新 onnxruntime 需设置环境变量 KMP_DUPLICATE_LIB_OK。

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

- 覆盖 ONNX 1.23.2 默认域全部 203 个算子的显式转换器
- 每个算子的转换均针对 onnxruntime 测试
- 2021 年起发布于 PyPI，通过 pip install 安装
- 提供完整算子覆盖清单 ONNX_OPERATOR_CHECKLIST.md

## 适用场景

- 将已有 ONNX 模型导入 PyTorch 环境继续训练或推理
- 迁移模型时需要在 PyTorch 生态中使用 ONNX 权重
- 验证模型转换后与 onnxruntime 输出的一致性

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
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 352 --> 354
    line [353, 353]
```

2026-12-20 353 → 2026-12-21 353（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1106a0984562` · [字段定义](../../DATASET.md)*
