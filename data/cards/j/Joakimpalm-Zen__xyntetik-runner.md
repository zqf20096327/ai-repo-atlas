# Joakimpalm-Zen/xyntetik-runner

⭐ 34 · C · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Joakimpalm-Zen/xyntetik-runner) · [官网](https://xyntetik.com) · 个人维护

**给本地跑 LLM 的开发者：单文件 C 语言 GGUF 推理引擎**

用纯 C 从零实现的单一二进制 GGUF 推理引擎，提供 HTTP 服务、OpenAI/Anthropic 兼容 API、终端交互聊天，支持量化文件制作（derive/rewrite）、KV 缓存压缩、LoRA 训练与可签名重放的运行记录。特色机制包括下载前读取文件头部预测模型能否装下、空闲内存占用低、token 耗尽时工具调用仍可解析。支持 CPU、NVIDIA GPU 与 Apple Silicon（Linux/macOS/Windows），Apache 2.0 许可。模型按清单验证，未知模型按名称拒绝。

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

- 读取模型前 16 MB 即预测在本机的 GPU/CPU 分层方案（72 例测试中命中 70 例）
- 单一 C 语言二进制，无 Python 与其他底层依赖
- 兼容 OpenAI 与 Anthropic API，标准 GGUF 文件
- 运行可签名重放，微调输出逐字节可复现

## 适用场景

- 在本地笔记本/工作站起一个兼容 OpenAI API 的模型服务
- 下载大模型前先判断它能否装进我的显卡和内存
- 自己量化压缩模型文件并测量与原模型的偏差
- 给编码 agent 接一个本地推理后端

## 场景标签

`推理引擎` `微调` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L41: - **One file.** A single program written from scratch in plain C. No Python,
> L45: - **Speaks what your tools speak.** Standard GGUF model files and the OpenAI
> L52: - **Yours.** Free forever under Apache 2.0, built in Sweden, and your prompts

## 星数曲线

```mermaid
xychart-beta
    title "Joakimpalm-Zen/xyntetik-runner 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-19", "2026-12-20"]
    y-axis "stars" 28 --> 35
    line [29, 30, 31, 32, 33, 34, 34]
```

2026-11-21 29 → 2026-12-20 34（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5f84837f0635` · [字段定义](../../DATASET.md)*
