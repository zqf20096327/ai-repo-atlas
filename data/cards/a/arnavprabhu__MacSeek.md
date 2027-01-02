# arnavprabhu/MacSeek

⭐ 21 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/arnavprabhu/MacSeek) · [官网](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF) · 个人维护

**面向 64GB Mac 从零编写的 DeepSeek Metal 推理引擎**

用 C++20/Objective-C++/Metal 4 为单一模型（DeepSeek-V4.1-Flash）在 Apple Silicon 64 GB Mac 上定制的推理引擎：GPU 保留稠密权重、热专家缓存于 GPU arena、其余 MoE 权重从 SSD 流式读取并由预测器预取，支持最长 200K 上下文。提供 OpenAI 兼容服务器与内置 web 聊天界面（127.0.0.1:8080），包含投机解码、状态快照保存/恢复，所有优化经 MACSEEK_* 环境变量可开关。仅面向 64GB 统一内存、macOS 26+ 的 Mac，模型约需 240 GB 磁盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPU 专家缓存 + SSD 流式读取，233 GB 模型可在 64 GB Mac 上运行并支持 200K 上下文
- 内置投机解码 drafter，输出与非投机解码 0 字节差异（bit-exact）
- OpenAI 兼容服务器与内置 web 聊天，支持流式、工具调用与推理内容
- 12 种量化格式的手写 Metal 4 kernel 与持久管线缓存（1.5–2.6 s 冷启动）

## 适用场景

- 在 64GB 内存的 Apple Silicon Mac 上本地运行 DeepSeek-V4.1-Flash 处理超长文档
- 通过 OpenAI 兼容接口把本地长上下文模型接入现有应用
- 以 web 聊天界面在本地进行长上下文对话与代码生成

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A from-scratch Metal inference engine for one model, tuned end to end:
> L78: - **OpenAI-compatible server and built-in web chat.** Streaming, tool calls, reasoning content, GPU sampling, and a
> L134: - Apple Silicon Mac with **64 GB** of unified memory and a fast internal SSD (tuned on an M5 Pro; other chips are 

## 星数曲线

```mermaid
xychart-beta
    title "arnavprabhu/MacSeek 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 22
    line [10, 13, 16, 17, 19, 21, 21]
```

2026-12-21 10 → 2027-01-02 21（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `d6279519a62e` · [字段定义](../../DATASET.md)*
