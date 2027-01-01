# srose69/v0id

⭐ 4 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/srose69/v0id) · 个人维护

**用 YAML 设计、训练并导出可在任意语言嵌入的小型语言模型**

v0id 把语言模型定义为一组 YAML 配置（stem、残差流、逐层注意力/FFN/MoE 选择），提供从训练到部署的完整路径：支持 AdamW、Muon 及 NVFP4 量化感知训练，训练输出打包为单文件 .srs 格式（含权重与 tokenizer），运行时内核由配置生成且不依赖 torch。模型可导出为 C 库（三函数 ABI，可从 C++/Rust/Zig/Java/PHP 等调用），另有 Go、WebAssembly、Java ME 原生后端与 OpenAI 兼容服务器。可指向 Telegram 导出记录训练个人风格模型，数据全部在本机处理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 配置组合模型结构：逐层注意力窗口、K/V 共享、token 调度、MoE 与 recurrent 层
- 内核按模型配置生成并缓存，.srs 单文件格式包含权重与 tokenizer
- 可嵌入 C/C++/Rust/Zig/Node/Java/C#/PHP，含 Go、WebAssembly、Java ME 后端
- 支持 Telegram 导出直接训练与 Hugging Face 数据集流式训练

## 适用场景

- 用自己的 Telegram 聊天记录训练一个模仿特定成员语气的模型
- 为功能机（Java ME）或网页（WASM）打包一个极小的聊天模型
- 针对特定语料预训练+SFT 后导出 .so 嵌入到其他程序

## 场景标签

`模型训练` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **Design a language model in a YAML file, train it, and run it on kernels generated for exactly that model, from any
> L10: - training with AdamW, Muon or 4-bit (NVFP4) quantization-aware training
> L80: - **Ship one file.** `pack.py` writes an `.srs`: config, weights (fp32, fp16 or NVFP4; SwiMGLU masks at 1 bit per w

## 星数曲线

```mermaid
xychart-beta
    title "srose69/v0id 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-24 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `910115561d53` · [字段定义](../../DATASET.md)*
