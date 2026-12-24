# LocalMaxxer/LocalMaxxer

⭐ 134 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/LocalMaxxer/LocalMaxxer) · [官网](https://LocalMaxxer.org) · 个人维护

**面向 8 GB GPU 用户的本地 Qwen 4 桌面推理应用**

基于自研 Rust + Vulkan 推理引擎与 Electron 界面的本地大模型桌面应用，主打在 8 GB 显存 GPU 上以最高 70 tok/s 输出、240 tok/s prefill 运行 Qwen 4 35B-A3B。机制包括专家缓存到 VRAM、每会话重排序缓存、CPU/GPU 并行、PCIe 流式传输与 speculative drafting。附带文件/终端/浏览器/搜索的 agent 工具、定时任务、离线语音输入与 AES-256-GCM 加密 PIN 锁。Windows/Linux 提供安装包与一键脚本，macOS 需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust+Vulkan 自研引擎，显存内专家缓存 + CPU/GPU 并行
- 8 GB GPU 运行 Qwen 4 35B-A3B，最高 70 tok/s 输出
- AES-256-GCM PIN 锁、三次错误清除、模型 SHA-256 校验
- agent 工具（文件/终端/浏览器/搜索）、定时任务、离线 Whisper 语音输入

## 适用场景

- 在没有云账号的前提下离线运行 Qwen 4 对话与写代码
- 让本地 agent 写文件、跑终端命令并自检结果
- 在消费级显卡上做长上下文（最高 1M token）的代码库分析
- 用定时任务在本机按计划执行提示词作业

## 场景标签

`推理引擎` `AI 助手` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L34:  Everything in LocalMaxxer: Qwen 4 at up to 70 tok/s, 240 tok/s prefill, runs on an 8 GB NVIDIA or AMD GPU, agent t
> L138: Qwen 4 has 35 billion parameters, but each token only needs about 3 billion of them. LocalMaxxer keeps the parts y
> L160: On top of the engine, it's a complete desktop app, with agent tools, scheduled jobs, offline voice typing and an e

## 星数曲线

```mermaid
xychart-beta
    title "LocalMaxxer/LocalMaxxer 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 3 --> 17
    line [4, 5, 6, 12, 16]
```

2026-12-18 4 → 2026-12-24 16（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `3ded9daefb46` · [字段定义](../../DATASET.md)*
