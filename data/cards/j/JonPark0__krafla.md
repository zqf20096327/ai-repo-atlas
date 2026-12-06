# JonPark0/krafla

⭐ 3 · C · MIT · 推送 2026-11-30 · [GitHub](https://github.com/JonPark0/krafla) · [官网](https://jonpark0.github.io/krafla/) · 个人维护

**无依赖 C11 推理引擎：让无 GPU 的旧 CPU 跑 INT8/INT4 LLM**

Krafla 是一个零依赖的 C11 推理运行时，运行 Llama 系列解码器 Transformer（INT8/INT4 权重），覆盖 x86-64 从 SSE2 到 AVX-512 VNNI、ARM 从 ARMv7 NEON 到 i8mm/SVE 的指令集。编译时按 ISA 选择内核并静态打包各 ISA 二进制；在缺少对应 ISA 的 CPU 上以退出码 3 报告缺失特性而非崩溃。支持从 Hugging Face safetensors 转换模型与 tokenizer，提供对话模式与 OpenAI 兼容服务器 ml_server。README 提供预编译二进制与源码构建两种获取方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编译时 ISA 内核绑定，任一线程数与 prompt batch 下输出位一致
- 支持 Llama 2/3、Mistral、Qwen2/2.5/3/3.5/3.6、SmolLM2/3、Gemma 2/3 的 HF safetensors 转换
- ml_server 提供 OpenAI 兼容 HTTP API（/v1/chat/completions、/v1/completions、/v1/models、流式）
- Q8_0、Q4_0 与混合精度量化，KV 缓存可选 F16/Q8

## 适用场景

- 在只有 SSE2 的旧 x86-64 机器或 32 位 ARMv7 板子上运行 LLM
- 在树莓派等低功耗设备上做本地文本生成与对话
- 通过 OpenAI 兼容接口把本地模型接入既有客户端工具
- 对模型做 Q4/Q8 量化并用 perplexity 工具测量

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: **A**rchitectures; formerly isa-lm) is a dependency-free C11 inference runtime
> L33: - **OpenAI-compatible server:** `ml_server` serves a model to the `openai`

## 星数曲线

```mermaid
xychart-beta
    title "JonPark0/krafla 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `a33006273f23` · [字段定义](../../DATASET.md)*
