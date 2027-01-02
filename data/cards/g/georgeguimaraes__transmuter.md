# georgeguimaraes/transmuter

⭐ 31 · Elixir · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/georgeguimaraes/transmuter) · 个人维护

**让 Elixir 开发者在 Nx 后端上运行 Hugging Face ONNX 模型**

一个 Elixir 库：把 ONNX 模型文件中的算子图逐算子实现为 Nx 操作，直接在 Nx 后端（Apple silicon 上的 EMLX、CUDA 或 CPU 上的 EXLA）执行，因此新增模型架构无需移植 Elixir 代码。提供文本（嵌入、分类、生成、问答等）、视觉（检测、分割、深度估计、SAM）、音频（Whisper 语音识别、TTS）三类任务 serving，结果形状与 Bumblebee/Python transformers 对齐。需要 Nx 1.1 与 EMLX 或 EXLA，模型无 ONNX 文件时可用 Optimum 导出一次。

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

- 实现 ONNX 标准域全部 203 个算子及 HF 导出常用的 contrib 算子
- 统一在 EMLX/EXLA 后端运行，支持 Nx.Serving 与 Nx.Defn.grad
- 文本/视觉/音频约 30 种任务 serving，覆盖 SAM、Florence-2、Whisper 等
- 编译期确定形状，支持 KV cache 解码器与 If 分支图

## 适用场景

- 在 Elixir/Erlang 应用中运行 Hugging Face 上尚无移植版本的模型
- 在 Apple silicon 上用 MLX GPU 执行 ONNX 推理
- 用 Nx.Serving 承载嵌入、NER、目标检测、语音识别等服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Transmuter runs Hugging Face ONNX models on any Nx backend, with no per-architecture code. Use EMLX on Apple silicon
> L7: Transmuter implements each operator one time, as Nx operations. It then runs a model by running its graph, operator 

## 星数曲线

```mermaid
xychart-beta
    title "georgeguimaraes/transmuter 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-23", "2026-12-31", "2027-01-02"]
    y-axis "stars" 25 --> 32
    line [26, 27, 28, 29, 30, 31, 31]
```

2026-12-04 26 → 2027-01-02 31（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bdb7ba9bccbf` · [字段定义](../../DATASET.md)*
