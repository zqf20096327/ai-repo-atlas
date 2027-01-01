# mavizao/napkin

⭐ 57 · C++ · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/mavizao/napkin) · [官网](https://huggingface.co/maviga/napkin) · 个人维护

**在 AMD Ryzen AI Max+ 395 上本地运行大模型的推理引擎**

NAPKIN 是针对 AMD Ryzen AI Max+ 395（gfx1151 GPU + XDNA 2 NPU，128 GB 共享内存）单芯片编写的原生推理引擎，提供 OpenAI 与 Anthropic 兼容 API、Web 聊天界面和实时仪表盘。自带 GPU kernel、权重加载器与调度器，不封装其他推理框架；支持推测解码、前缀缓存、常驻权重进程和最多四路并发请求。通过 git clone 源码安装，需要 64 GB 内存分配给 GPU 与 Python 3.12；模型权重许可归各作者所有。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI 与 Anthropic 兼容 API 及 Web 聊天、实时仪表盘
- 自研 HIP GPU kernel、权重加载器与调度器，不封装 llama.cpp/vLLM/PyTorch
- 支持推测解码、前缀缓存与权重常驻进程，最多四路并发请求
- 支持文本与图像输入、工具调用、thinking 档位，最长上下文 262,144

## 适用场景

- 在 Ryzen AI Max+ 395 机器上本地部署并运行大模型
- 用兼容 API 让现有 OpenAI/Anthropic 客户端对接本地模型
- 通过包装脚本在本地模型上运行 Claude Code

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6:  A native inference engine written for one chip: its GPU, its NPU and its 128 GB of shared memory.
> L20: NAPKIN downloads a model, loads it into GPU memory and serves it on your machine, with an **OpenAI and Anthropic co
> L21: API**, a web chat and a live dashboard. It does not wrap llama.cpp, vLLM or PyTorch: the GPU kernels, the weight lo

## 星数曲线

```mermaid
xychart-beta
    title "mavizao/napkin 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 12 --> 61
    line [16, 18, 46, 50, 57]
```

2026-12-26 16 → 2027-01-01 57（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `64fda2b9fb6a` · [字段定义](../../DATASET.md)*
