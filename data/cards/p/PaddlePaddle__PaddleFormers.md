# PaddlePaddle/PaddleFormers

⭐ 12,957 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/PaddlePaddle/PaddleFormers) · 组织维护 · 中文 README

**基于 PaddlePaddle 的大模型训练库：预训练与后训练 LLM/VLM**

基于百度 PaddlePaddle 框架搭建的 Transformers 库，为 LLM 与 VLM 提供从预训练到后训练（CPT/SFT/LoRA/DPO）的全流程训练能力，支持张量并行、流水线并行、专家并行等分布式训练策略与 FP8 低精度训练。API 设计与 Hugging Face Transformers 保持一致，训练产物兼容 Safetensors 格式。面向需要训练大模型的开发者，支持昆仑芯、天数智芯等国产计算平台。另提供 tokenizer/processor 的轻量安装模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 100+ 主流 LLM 与 VLM 的训练（DeepSeek、Qwen、GLM、ERNIE 系列）
- 后训练覆盖 CPT/SFT/LoRA/DPO，含 Function Call 与 Thinking 能力训练
- 支持张量/流水线/专家并行与 FP8 低精度训练
- 适配昆仑芯 P800、天数天垓150、沐曦 C550 等国产芯片

## 适用场景

- 对开源大模型进行 SFT 或 LoRA 微调
- 在国产 GPU 平台上进行大模型预训练
- 训练支持 Function Call 或 Thinking 能力的模型
- 训练后导出 Safetensors 权重并用 FastDeploy/vLLM 部署

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: PaddleFormers 是基于百度深度学习框架 PaddlePaddle 搭建的 Transformers 库，旨在为 PaddlePaddle 生态提供与 Hugging Face Transformers 项目对等的模型接口
> L25: * **全流程能力支持：** PaddleFormers 实现了从预训练到后训练的全流程训练能力支持，其中后训练支持 CPT / SFT / SFT-LoRA / DPO / DPO-LoRA 等主流能力，帮助用户高效、便捷地完成
> L305: PaddleFormers 在 API 设计上与 Hugging Face Transformers 保持了高度一致，使用示例如下：

## 星数曲线

```mermaid
xychart-beta
    title "PaddlePaddle/PaddleFormers 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 12953 --> 12966
    line [12965, 12962, 12963, 12964, 12963, 12964, 12965, 12964, 12963, 12960, 12958, 12957, 12956, 12954, 12955, 12957, 12957]
```

2026-12-03 12,965 → 2027-01-02 12,957（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b14e0a2c928f` · [字段定义](../../DATASET.md)*
