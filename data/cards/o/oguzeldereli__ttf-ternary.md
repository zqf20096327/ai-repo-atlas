# oguzeldereli/ttf-ternary

⭐ 56 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/oguzeldereli/ttf-ternary) · 个人维护

**无主权重训练/转换三值 LLM 的训练器**

实现 two-timescale threshold flips（TTF）方法的 PyTorch 训练器：权重全程以 1.6 比特打包（每字节 5 个 trit），优化器状态为低秩、约每权重 1 字节，替代 12-16 字节的主权重加 Adam。支持从头训练或从三值检查点继续训练 Llama 风格模型与 Qwen3.5/3.8，含 BitNet b1.58 与全精度基线对照、评估脚本，并可导出 .ttf（GGUF 容器）供 ttf-home 的 llama.cpp 运行时推理。仅支持 Linux + NVIDIA GPU 训练，macOS/Windows 不支持训练。配套仓库 ttf-conversion 与 ttf-home 分别负责预训练模型转换与家用一体流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 权重保持 1.6-bit 打包训练，无浮点主权重副本
- 23B 参数模型在单张 16 GB GPU 上训练（状态卸载至主机内存）
- 支持 Llama 风格、Qwen3.5/3.8（dense 与 Flash-Next MoE）与 BitNet b1.58
- 导出 .ttf（GGUF 容器）供无 Python 的 llama.cpp 运行时推理

## 适用场景

- 在消费级显卡上从头训练三值语言模型
- 把 Hugging Face 预训练模型转换为三值检查点后做恢复训练
- 与 BitNet b1.58 / 全精度基线在相同数据与调度下对比验证损失
- 导出 GGUF 模型在本地 llama.cpp 运行时上推理

## 场景标签

`模型量化` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L6: Train ternary ({-1, 0, +1}) language models **without full-precision master weights**. The weights stay packed at 1.
> L22: |**ttf-ternary** (this one)|the trainer: TTF from scratch or from a ternary checkpoint, Llama-style models and Qwen
> L46: pip install "ttf-ternary[data] @ git+https://github.com/oguzeldereli/ttf-ternary"

## 星数曲线

```mermaid
xychart-beta
    title "oguzeldereli/ttf-ternary 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-19", "2026-12-23", "2026-12-27", "2027-01-02"]
    y-axis "stars" 52 --> 57
    line [53, 54, 55, 56, 56]
```

2026-12-03 53 → 2027-01-02 56（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7f88a5e1851b` · [字段定义](../../DATASET.md)*
