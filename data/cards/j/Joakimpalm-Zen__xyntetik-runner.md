# Joakimpalm-Zen/xyntetik-runner

⭐ 35 · C · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Joakimpalm-Zen/xyntetik-runner) · [官网](https://xyntetik.com) · 个人维护

**单二进制本地 GGUF 推理引擎：可校验模型适配并运行**

用 C 从零编写的单文件 GGUF 推理引擎，提供下载前拟合判断（读取模型头 16 MB 输出 GPU/CPU 分层方案）、量化派生工具（runner derive 按目标尺寸生成并测量保真度）、KV 缓存压缩（约 41% 常规空间）、LoRA 训练与可签名重放的运行回执。CPU/CUDA/Metal 后端，兼容 OpenAI 与 Anthropic API。Apache 2.0，通过二进制下载或 Homebrew 安装，支持 Linux/macOS/Windows。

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

- --info fit 读取模型前几 MB 判断本机可否运行及分层方案
- OpenAI 与 Anthropic 兼容 API，HTTP 服务于 127.0.0.1:8080
- runner derive 一条命令生成量化文件并测量与原模型的偏差
- 工具调用在 token 耗尽时仍可解析，运行可签名重放

## 适用场景

- 下载 20 GB 模型前先判断显存/内存是否够用
- 本地启动 GGUF 模型给现有应用与编码 agent 提供接口
- 自行量化大模型文件并对照原模型测量保真度
- 需要可复现、可验证的本地推理运行记录

## 场景标签

`推理引擎` `模型量化` `微调` · 领域:训练与推理

## 证据(README 行号)

> L41: - **One file.** A single program written from scratch in plain C. No Python,
> L45: - **Speaks what your tools speak.** Standard GGUF model files and the OpenAI
> L46:  and Anthropic APIs, so your apps and coding agents connect without changes.

## 星数曲线

```mermaid
xychart-beta
    title "Joakimpalm-Zen/xyntetik-runner 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 28 --> 36
    line [29, 30, 31, 32, 33, 34, 35, 35]
```

2026-11-24 29 → 2026-12-23 35（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7923686ed1f8` · [字段定义](../../DATASET.md)*
