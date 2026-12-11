# Joakimpalm-Zen/xyntetik-runner

⭐ 33 · C · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Joakimpalm-Zen/xyntetik-runner) · [官网](https://xyntetik.com) · 个人维护

**单二进制 GGUF 本地推理引擎：拟合预估、量化、签名可复现**

用纯 C 编写的单文件 GGUF 推理引擎，无 Python 依赖。核心能力包括：下载前读取模型前几 MB 预判是否适配本机（--info fit）、按目标体积自行量化生成模型文件（runner derive）、KV 缓存压缩（--kv k8v4/q8）、空闲时低内存驻留、token 用尽时工具调用仍可解析，以及运行记录签名与重放。提供 HTTP 服务与终端交互，兼容 OpenAI/Anthropic API，CPU/CUDA/Metal 后端，Apache 2.0 许可。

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

- 下载前用模型头 16 MB 预判 GPU/CPU 层切分（70/72 测试命中）
- runner derive 一条命令量化模型并写入保真度测量
- --kv k8v4 将上下文缓存压至约 41% 体积
- 每次运行可签名并字节级重放；工具调用在 token 耗尽时仍可解析

## 适用场景

- 下载 20GB 模型前先判断本机显存/内存是否装得下
- 本地起一个兼容 OpenAI API 的推理服务供 agent 调用
- 自行生成经过保真度测量的量化模型文件

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L41: - **One file.** A single program written from scratch in plain C. No Python,
> L45: - **Speaks what your tools speak.** Standard GGUF model files and the OpenAI
> L46:  and Anthropic APIs, so your apps and coding agents connect without changes.

## 星数曲线

```mermaid
xychart-beta
    title "Joakimpalm-Zen/xyntetik-runner 星数(近 7 点)"
    x-axis ["2026-11-12", "2026-11-15", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-11"]
    y-axis "stars" 28 --> 34
    line [30, 29, 30, 31, 32, 33, 33]
```

2026-11-12 30 → 2026-12-11 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `84141e07c9eb` · [字段定义](../../DATASET.md)*
