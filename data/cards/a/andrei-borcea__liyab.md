# andrei-borcea/liyab

⭐ 16 · C++ · Apache-2.0 · 推送 2026-10-31 · [GitHub](https://github.com/andrei-borcea/liyab) · 个人维护

**在手机上流式运行超内存 GGUF 大模型的 C++ 推理引擎**

C++20 编写的 GGUF 推理引擎，支持 Android、iOS、macOS 与 Linux，核心机制是从存储流式读取权重以运行超过 RAM 容量的模型，并按设备温度预测进行 token 调速。支持 27 种权重格式、MoE/循环/稀疏注意力路径、投机解码、JSON/schema 约束与工具调用，提供 OpenAI/Anthropic Messages/gRPC 本地 API（默认关闭）。附带 Flutter 助手应用与 CLI；Windows 为未编译移植态，Linux 桌面应用与原生验证尚待完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 权重流式读取支持运行超过 RAM 的模型，MoE 专家缓存带预取与直接 I/O
- 按首段时间自动选择 CPU/GPU 后端（Metal/Vulkan/NEON/AVX2）
- 提供 OpenAI、Anthropic Messages 与 gRPC 本地 API，回环地址加令牌认证，默认关闭
- 内置 `liyab-cli --doctor` 输出模型适配性与解码上限报告

## 适用场景

- 在手机上本地运行 GGUF 大模型进行私密对话
- 在内存有限的设备上流式运行超过 RAM 的模型
- 本地部署兼容 OpenAI API 的推理服务
- 为设备构建私有离线助手应用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: C++20 inference engine for GGUF models, with a Flutter assistant for Android and macOS.
> L22: |Inference|GGUF v2/v3, split files, 27 weight formats; dense, MoE, recurrent and latent/sparse attention paths|
> L30: |Local API|OpenAI, Anthropic Messages and gRPC; loopback, token authentication, off by default|

## 星数曲线

```mermaid
xychart-beta
    title "andrei-borcea/liyab 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-03 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `223421de09a8` · [字段定义](../../DATASET.md)*
