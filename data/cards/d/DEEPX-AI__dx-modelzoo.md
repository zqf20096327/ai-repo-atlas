# DEEPX-AI/dx-modelzoo

⭐ 27 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/DEEPX-AI/dx-modelzoo) · [官网](https://developer.deepx.ai/modelzoo/) · 组织维护

**为 DEEPX NPU 用户管理、评测与编译视觉模型**

以 Python 包与 CLI（dxmz）形式提供，通过每个模型一份 YAML 文件统一管理预处理、后处理、评测与 NPU 编译。内置分类、检测、分割等计算机视觉模型库，可在 ONNX Runtime（onnx profile）或 NPU（c-lite/q-lite/q-pro profile）上运行同一模型。依赖 DX-RT 与 DX-COM（仅在 NPU 编译/运行时需要），支持 @REGISTRY 注册自定义预处理、后处理、数据集与评测器。源代码采用 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每模型一个 YAML 文件驱动预处理/后处理/评测/编译
- 同一模型可在 ONNX Runtime 或 NPU 多种 profile 运行
- @REGISTRY.register() 扩展自定义预处理、后处理、数据集与评测器
- 内置 490+ 预训练计算机视觉模型库

## 适用场景

- 在 DEEPX NPU 上编译并量化部署视觉模型
- 用统一流程评测模型的 ONNX 与 NPU 精度
- 注册自定义前后处理接入自己的模型

## 场景标签

`模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L3: **Evaluate, compile and manage models for DEEPX NPUs from a single YAML file.**
> L8: DX-ModelZoo (repo/package `dx-modelzoo`, import `dx_modelzoo`, CLI `dxmz`) manages model preprocessing,
> L14: - **One YAML, many profiles** — run the same model on ONNX Runtime (`onnx`) or the NPU (`c-lite`, `q-lite`, `q-pro`

## 星数曲线

```mermaid
xychart-beta
    title "DEEPX-AI/dx-modelzoo 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-15", "2026-12-28", "2027-01-02"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-12-03 25 → 2027-01-02 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `59611fa509d9` · [字段定义](../../DATASET.md)*
