# JayceHuang/dsh-hxm-bdmx

⭐ 43 · JavaScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/JayceHuang/dsh-hxm-bdmx) · [官网](https://bdmx.ai) · 个人维护 · 中文 README

**给 DeepSeek Harness 用户的本地模型插件：按配置推荐并一键运行模型**

DeepSeek Harness（DSH）的本地模型插件：检测电脑配置（苹果芯片统一内存、NVIDIA 显存或仅 CPU）后按「流畅/能跑/能跑但慢/跑不动」分级推荐模型，一键完成下载（优先魔搭源，支持断点续传与校验）、安装 llama.cpp 推理引擎、启动并把模型接入 DSH 模型列表。支持从 LM Studio/Ollama 等已有目录复用模型文件，附带 11 题一键体检。仅支持苹果芯片 Mac、64 位 Windows（Linux 未实测），不支持 Intel 芯片 Mac。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按电脑硬件配置分级推荐模型并一键下载启动
- 自动安装 llama.cpp 推理引擎（Metal/Vulkan 版）并接入 DSH
- 复用 LM Studio、Ollama、Hugging Face、魔搭已有模型文件
- 11 道题一键体检并生成本地报告

## 适用场景

- 在 DeepSeek Harness 里不写命令行就能跑本地模型
- 断网环境下让对话内容不出本机
- 不确定电脑配置能跑哪个模型时获取推荐与实测速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15:  DeepSeek Harness 插件
> L34: |**点一下就能用**|插件看一眼你的电脑配置，推荐一个跑得动的模型。点「下载并启动」，下载、安装推理引擎、启动、接入 DSH 一次做完。|
> L90: 5. **启动**：第一次启动会自动安装推理引擎（llama.cpp 官方版本，优先从魔搭下载，几秒钟装好），之后把模型读进内存。

## 星数曲线

```mermaid
xychart-beta
    title "JayceHuang/dsh-hxm-bdmx 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 13 --> 45
    line [15, 18, 21, 23, 30, 40, 43]
```

2026-12-13 15 → 2026-12-19 43（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `fa144a0a8ba3` · [字段定义](../../DATASET.md)*
