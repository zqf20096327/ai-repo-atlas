# georgeguimaraes/transmuter

⭐ 30 · Elixir · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/georgeguimaraes/transmuter) · 个人维护

**Elixir 库：在 Nx 后端上运行 Hugging Face ONNX 模型**

以 Elixir 库形式实现的 ONNX 图执行器：将 ONNX 标准的全部 203 个算子各实现一次为 Nx 操作，通过逐算子运行模型图来执行 Hugging Face 导出的 ONNX 文件，不移植具体模型架构，新架构无需新增代码。支持 EMLX（Apple silicon Metal GPU/CPU）与 EXLA（CUDA/CPU）后端，结果为普通 Nx 张量，可与 Nx.Serving 和 Nx.Defn.grad 配合。提供文本、视觉、音频三类 serving，覆盖嵌入、分类、检测、分割、生成、语音识别、语音合成等任务；输出形状与值对齐 Python transformers 管线。依赖 Nx 1.1 与 EMLX/EXLA。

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

- 实现 ONNX 标准域全部 203 个算子及 Hugging Face 导出所用贡献算子（含 MoE/QMoE）
- EMLX 后端支持 Apple silicon Metal GPU，GPU 上保留 4/8-bit MatMulNBits 量化张量
- 提供 Text/Vision/Audio 三类 serving，覆盖嵌入、NER、检测、分割、Whisper 语音识别、VITS 语音合成等
- 编译期设置形状，支持 KV cache 解码器与含 If 分支的图

## 适用场景

- 在 Elixir 应用中运行 Bumblebee 尚未移植的 Hugging Face 模型
- 在 Apple silicon 或 NVIDIA GPU 上做本地模型推理服务
- 用 Nx.Serving 承载文本嵌入、目标检测、语音识别等推理任务

## 场景标签

`推理引擎` `语音识别` `语音合成` `目标检测` · 领域:内容生成

## 证据(README 行号)

> L3: Transmuter runs Hugging Face ONNX models on any Nx backend, with no per-architecture code. Use EMLX on Apple silicon
> L7: Transmuter implements each operator one time, as Nx operations. It then runs a model by running its graph, operator 

## 星数曲线

```mermaid
xychart-beta
    title "georgeguimaraes/transmuter 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 25 --> 31
    line [26, 27, 28, 29, 30, 30]
```

2026-11-25 26 → 2026-12-24 30（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4710e28cf1de` · [字段定义](../../DATASET.md)*
