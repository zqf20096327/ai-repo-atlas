# Djoe-Denne/wav2vec2-rs

⭐ 15 · Rust · 推送 2026-12-22 · [GitHub](https://github.com/Djoe-Denne/wav2vec2-rs) · 个人维护

**Rust 的 CTC 强制对齐库：词级毫秒时间戳**

Rust 实现的 CTC 强制对齐库，使用 wav2vec2 声学模型将已知文本映射到音频，输出词级毫秒精度时间边界与逐词置信度。管线包含归一化、前向推理、log-softmax、Viterbi DP 与分词分组；提供 CPU、wgpu、CUDA 三条 Viterbi 后端和 Candle/ONNX Runtime 两种模型运行时，各阶段以 trait 抽象可替换。附带 alignment_report CLI 用于质量评估与性能基准，输出 JSON 报告与 TextGrid 文件。安装需 Rust 1.75+ 并本地编译，模型文件（safetensors 或 ONNX）需自备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CPU/wgpu/CUDA 三条 Viterbi 后端实现相同 DP 逻辑，输出一致路径
- Candle 与 ONNX Runtime 双模型运行时，CUDA 支持零拷贝 GPU 路径
- 带 reachability-band 剪枝的 O(T·S) CTC Viterbi 对齐
- alignment_report CLI 输出 JSON 质量报告与 TextGrid 文件

## 适用场景

- 为字幕生成确定每个词的精确时间边界
- 语音语料库标注与有声书切分
- 发音分析与对齐质量评估基准

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: A Rust library for **CTC forced alignment** using wav2vec2 acoustic models. Maps a known transcript onto an audio si
> L9: The library implements the full pipeline — from raw audio to timestamped words — with three parallel Viterbi backend
> L16: - **Three compute backends**: CPU (always available), wgpu (Vulkan/DX12/Metal), CUDA with zero-copy ORT integration

## 星数曲线

```mermaid
xychart-beta
    title "Djoe-Denne/wav2vec2-rs 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-10", "2027-01-01"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-03 14 → 2027-01-01 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1211b61ee7fb` · [字段定义](../../DATASET.md)*
