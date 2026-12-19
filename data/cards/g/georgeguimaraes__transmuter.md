# georgeguimaraes/transmuter

⭐ 29 · Elixir · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/georgeguimaraes/transmuter) · 个人维护

**Elixir 开发者在任意 Nx 后端运行 Hugging Face ONNX 模型**

Transmuter 将 ONNX 计算图翻译为 Nx 操作，按图逐算子执行，而非逐个移植模型架构，因此无需为每个新架构编写 Elixir 代码。文本任务（嵌入、分类、生成、问答、翻译）、视觉任务（检测、分割、SAM 掩码、多模态对话）与音频任务（Whisper 语音识别、VITS 语音合成）以 Nx.Serving 形式提供，输出形状与 Bumblebee/Python transformers 对齐。支持 EMLX（Apple silicon Metal/CPU，含量化权重打包）与 EXLA（CUDA/CPU）后端，覆盖 ONNX 标准域全部 203 个算子，结果与 ONNX Runtime 对照验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次实现算子即可运行新架构，无需逐架构移植
- 文本/视觉/音频三类 Nx.Serving，覆盖嵌入、检测、分割、生成、语音识别与合成
- EMLX 支持 Apple Metal GPU 上打包运行的 4/8-bit 量化权重，EXLA 支持 CUDA
- 支持 ONNX 标准域全部 203 个算子及 HF 导出用 contrib 算子（含 MoE/QMoE）

## 适用场景

- 在 Elixir/Nx 环境中直接运行 Bumblebee 尚未移植的 Hugging Face ONNX 模型
- 为 Elixir 应用添加文本嵌入、图像检测或 Whisper 语音识别等推理能力
- 在 Apple silicon 或 NVIDIA GPU 上以同一代码路径切换推理后端

## 场景标签

`推理引擎` `语音识别` `语音合成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L3: Transmuter runs Hugging Face ONNX models on any Nx backend, with no per-architecture code. Use EMLX on Apple silicon
> L7: Transmuter implements each operator one time, as Nx operations. It then runs a model by running its graph, operator 
> L20: - The result is plain Nx. It runs on EMLX and EXLA, it works with `Nx.Serving`, and `Nx.Defn.grad` can differentiat

## 星数曲线

```mermaid
xychart-beta
    title "georgeguimaraes/transmuter 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19"]
    y-axis "stars" 24 --> 30
    line [25, 26, 27, 28, 29, 29]
```

2026-11-20 25 → 2026-12-19 29（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b742d59a7773` · [字段定义](../../DATASET.md)*
