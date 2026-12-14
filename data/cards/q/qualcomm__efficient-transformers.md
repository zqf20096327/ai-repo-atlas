# qualcomm/efficient-transformers

⭐ 103 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/qualcomm/efficient-transformers) · [官网](https://qualcomm.github.io/efficient-transformers/) · 组织维护

**把 HuggingFace 预训练模型转换为 Qualcomm Cloud AI 加速器可运行格式的库**

面向需要在 Qualcomm Cloud AI（AI100/AI200 等）加速器上部署模型的开发者：读取 HF transformers 格式的预训练模型与 checkpoint，通过重实现 LLM 模块、图变换（低精度执行、数学等价替换）、权重 Patcher、ONNX 导出器等机制生成推理就绪的部署形态，附带示例应用、demo notebook 与单元测试模板。安装需从 Git 仓库或自建 wheel 进行（README 提示避免未经官方确认的 PyPI 包），运行依赖 Qualcomm Cloud AI 硬件及 Apps SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 LLM 模块重实现、图变换、ONNX 导出与权重映射的完整转换链路
- 支持持续批处理、离散化服务（disaggregated serving）、推测解码、FP8/4-bit 量化模型推理
- 持续更新对 Llama、Qwen、Gemma、GLM、InternVL 等模型的支持
- 附示例应用、demo notebook 与单元测试模板

## 适用场景

- 在 Qualcomm Cloud AI 加速器上部署 HuggingFace 上的开源大模型
- 将预训练 LLM 转换为低精度优化的推理就绪形态
- 为自有模型参考文档进行适配修改以支持该硬件

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L80: This library provides reimplemented blocks of LLMs which are used to make the models functional and highly performa
> L85: 1. Reimplemented blocks from Transformers <link> which enable efficient on-device retention of intermediate states.
> L90: 6. Exporter module to export the model source into a `ONNX` Graph.

## 星数曲线

```mermaid
xychart-beta
    title "qualcomm/efficient-transformers 星数(近 5 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-12-03", "2026-12-13", "2026-12-14"]
    y-axis "stars" 101 --> 105
    line [102, 103, 104, 103, 103]
```

2026-11-15 102 → 2026-12-14 103（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `e4349ff63645` · [字段定义](../../DATASET.md)*
