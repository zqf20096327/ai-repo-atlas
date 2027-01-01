# eliorodr2104/checkpoint-to-silicon

⭐ 5 · C · MIT · 推送 2026-12-29 · [GitHub](https://github.com/eliorodr2104/checkpoint-to-silicon) · [官网](https://huggingface.co/eliorodr2104/c2si-qwen4-35b-a3b-compiled-m4) · 个人维护

**把 HuggingFace LLM 编译为 Apple Silicon 原生 arm64 可执行文件的 AOT 编译器**

c2si 读取本地 HuggingFace 检查点的配置与张量，按模型选择逐矩阵/逐专家的量化精度（稠密 3–6 bit，MoE 路由专家 2–4 bit），生成针对该模型定制调度计划的 macOS arm64 可执行文件；MoE 模型的专家权重存于配套 .experts 文件用于流式加载。编译流程含校准测量、变换、生成调优和质量校验（JSON 报告）。附带终端聊天 TUI，支持模型切换、推理开关等快捷键。要求 macOS 15+ 编译，M1 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐矩阵/逐专家量化分配与编译时质量校验（JSON 报告）
- MoE 专家权重经 .experts 文件流式加载
- 生成针对单个模型定制的执行调度与原生内核
- 附带终端聊天 TUI，支持 Tab 切换模型与推理控制

## 适用场景

- 把本地 HuggingFace 检查点编译为 Mac 上直接运行的二进制
- 在 M4 等 Apple Silicon 上离线运行量化后的 MoE 模型
- 对比不同精度方案下的 prefill/decode 吞吐与困惑度变化

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: `c2si` compiles a local Hugging Face language model for inference on Apple Silicon. It reads the checkpoint’s config
> L28: 4. **Generate and tune the executable.** Lowering emits the calls, dimensions, weight offsets and execution order f
> L35: The terminal chat (TUI) runs on Apple Silicon (macOS arm64, Python 3.9+, Command Line Tools). Prebuilt decoders tar

## 星数曲线

```mermaid
xychart-beta
    title "eliorodr2104/checkpoint-to-silicon 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-30 5 → 2027-01-01 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `24bf1af66e51` · [字段定义](../../DATASET.md)*
