# alex0com/LocalAgentShell

⭐ 4 · Swift · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/alex0com/LocalAgentShell) · 个人维护

**在 iPhone 上本地运行 LLM 并让 agent 在内置 Linux 中执行任务**

iOS 应用，将四件事合并：用 MLX 在手机上运行开放权重模型（Qwen3.5、Gemma、LFM2.5 等，可从 Hugging Face 下载），每个项目运行一个 ARM64 Linux 容器（Debian/Ubuntu/Fedora/Arch/Alpine 等约 25 种发行版），为小模型设计的小型 agent（含文件读写、shell、装包、抓网页等工具），以及数据留在本地的隐私设计（无账号无分析）。也支持服务器模型或 OpenAI 兼容/Anthropic 云 API。需用 Mac + Xcode 从源码构建安装，App Store 无现成包说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- MLX 在设备上运行开放权重模型，Qwen3.5 4B 约 24 tokens/s（iPhone 17 Pro Max）
- 每个项目内置真实 64 位 ARM64 Linux 容器，含发行版包管理器
- agent 工具含包名映射、sudo 处理、缩进容错等针对小模型的设计
- KV cache 跨工具调用复用与上下文摘要，支持长任务

## 适用场景

- 在手机上离线让 agent 写代码、跑脚本、装包
- 在 iOS 内的真实 Debian/Alpine 环境中实验 Linux 命令
- 不联网使用本地模型完成文件处理任务

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L5:  An AI agent that lives on your iPhone.
> L6:  It runs a model on the phone, works in a real 64-bit Linux inside the app (Debian by default),
> L21: - **A model on the device.** Open-weight models (Qwen3.5, Gemma 4, LFM2.5, …) run on the phone
> L26: - **A real 64-bit Linux per project.** SwiptermKit

## 星数曲线

```mermaid
xychart-beta
    title "alex0com/LocalAgentShell 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-30 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7d5047b8d1fd` · [字段定义](../../DATASET.md)*
