# aiddevgen-dev/aidevgen-engine

⭐ 45 · C++ · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/aiddevgen-dev/aidevgen-engine) · [官网](https://aidevgen.org) · 组织维护

**在消费级 CPU/GPU 上本地运行 Qwen4-35B-A3B 的推理引擎**

基于 llama.cpp 的 fork，面向本地/私有化 LLM 推理：针对 35B 参数、约 3B 激活的 MoE 模型 Qwen4-35B-A3B 做优化，同时兼容其他 GGUF 模型。所有优化通过 AIDEV_* 环境变量开启，默认与上游行为一致，涉及数学路径的改动在发布前做输出一致性校验。提供 Windows/Linux 预编译包，启动后自动检测硬件、下载对应量化模型并在浏览器打开本地聊天界面（127.0.0.1:8080）。提供 llama-server 的限流、看门狗、检查点等运行时配置项。ARM 与 macOS 无预编译包，需自行构建（项目未测试）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 llama.cpp 的 fork，所有优化经 AIDEV_* 开关逐项启用，默认关闭
- 涉及数学的改动对照未标记路径验证输出一致后才发布
- 提供 Windows/Linux 预编译二进制，自动检测硬件并下载对应模型
- llama-server 附带限流、slot 看门狗、prompt-resume 检查点等配置

## 适用场景

- 在没有数据离开内网的前提下本地运行大参数 MoE 模型
- 在消费级 CPU 或 8GB+ 显存 GPU 上做本地聊天推理
- 需要逐项开关并验证的推理优化实验

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **Run Qwen4-35B-A3B locally.** Fast, verified local LLM inference on consumer CPUs and GPUs, with
> L8: Built by aidevgen, a local AI development company that delivers private AI and on-premise AI deployments: self-hoste
> L10: **aidevgen engine** is built on llama.cpp, tuned to run
> L116: That's it: aidevgen detects your hardware, downloads the right Qwen4-35B-A3B model for it once

## 星数曲线

```mermaid
xychart-beta
    title "aiddevgen-dev/aidevgen-engine 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 33 --> 46
    line [34, 45]
```

2026-12-23 34 → 2026-12-24 45（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `fbec8a4fe369` · [字段定义](../../DATASET.md)*
