# aiddevgen-dev/aidevgen-engine

⭐ 52 · C++ · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/aiddevgen-dev/aidevgen-engine) · [官网](https://aidevgen.org) · 组织维护

**消费级 CPU/GPU 上本地快速运行 Qwen4-35B-A3B 的 LLM 推理引擎**

基于 llama.cpp 的本地推理引擎，针对 35B 参数、约 3B 激活的 MoE 模型 Qwen4-35B-A3B 在消费级硬件上的解码速度做优化，同时兼容其他 GGUF 模型。全部优化通过 AIDEV_* 环境变量逐项开关、默认关闭，涉及数值路径的改动在合入前与上游路径做同输出校验。提供 Windows/Linux 预编译二进制，解压即用，自动检测硬件、下载对应模型并在浏览器打开本地聊天界面（127.0.0.1:8080）；macOS/ARM 需从源码构建且未经该项目测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预置 4 个 GGUF 模型（Mango/Kiwi/Cherry/Durian）按硬件自动选择
- 全部优化为 AIDEV_* 可选开关，默认保持上游 llama.cpp 行为
- 数值类改动经交替 A/B 测量并与未加开关路径做同输出校验
- RAM 分层与专家预取支持内存不足以容纳全部专家的机器

## 适用场景

- 在无 GPU 或显存不足的家用电脑上本地运行大参数 MoE 模型
- 数据不出内网的自托管/私有化 LLM 部署
- 通过 llama-server 提供 headless 服务端推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: **aidevgen engine** is built on llama.cpp, tuned to run
> L12: consumer CPUs and GPUs, and to work well with other GGUF models generally. Every optimization in
> L131: That's it: aidevgen detects your hardware, downloads the right Qwen4-35B-A3B model for it once

## 星数曲线

```mermaid
xychart-beta
    title "aiddevgen-dev/aidevgen-engine 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 33 --> 53
    line [34, 45, 52]
```

2026-12-23 34 → 2026-12-25 52（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4f1eeccb710b` · [字段定义](../../DATASET.md)*
