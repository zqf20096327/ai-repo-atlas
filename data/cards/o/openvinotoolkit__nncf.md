# openvinotoolkit/nncf

⭐ 1,230 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/openvinotoolkit/nncf) · 组织维护

**面向开发者的神经网络压缩框架：优化 OpenVINO 推理**

NNCF 以 Python 包形式提供后训练量化、权重压缩、量化感知训练、剪枝等压缩算法，支持 PyTorch、TorchFX、ONNX 与 OpenVINO 四种后端，可在独立模式下构建使用。后训练量化只需约 300 个样本的校准数据集即可执行 8-bit 量化；提供统一接口的模型图自动变换、分布式训练支持与压缩模型导出。被 HuggingFace Optimum Intel、Ultralytics、ExecuTorch、Microsoft Olive 等第三方仓库集成为压缩后端。系统要求取决于所用后端。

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

- 后训练量化与权重压缩支持 OpenVINO/PyTorch/TorchFX/ONNX 后端
- 训练时压缩支持 QAT、带 LoRA/NLS 的权重量化与剪枝（PyTorch）
- 提供 Jupyter notebook 教程、压缩示例脚本与 Model Zoo 页面
- 作为压缩后端集成于 HuggingFace Optimum Intel 等第三方管线

## 适用场景

- 将 PyTorch/ONNX 模型量化后部署到 OpenVINO 推理
- 压缩 LLM 权重（如 TinyLlama 的 INT4 权重压缩）
- 通过 optimum-cli 导出带 INT4 量化权重的模型
- 在训练管线中集成量化感知训练以保持精度

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: Neural Network Compression Framework (NNCF) provides a suite of post-training and training-time algorithms for
> L30: The framework is organized as a Python\* package that can be built and used in a standalone mode. The framework
> L186: - HuggingFace Optimum Intel

## 星数曲线

```mermaid
xychart-beta
    title "openvinotoolkit/nncf 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1223 --> 1230
    line [1224, 1225, 1224, 1225, 1226, 1227, 1228, 1229, 1228, 1228]
```

2026-12-04 1,224 → 2027-01-02 1,228（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `6bb3c0e70142` · [字段定义](../../DATASET.md)*
