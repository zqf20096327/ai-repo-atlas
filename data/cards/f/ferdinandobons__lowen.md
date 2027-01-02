# ferdinandobons/lowen

⭐ 35 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ferdinandobons/lowen) · [官网](https://ferdinandobons.github.io/lowen/) · 个人维护

**在 8 GB 内存的 Apple Silicon Mac 上本地运行大模型**

面向内存有限的 Apple Silicon Mac 的本地推理引擎：将 Qwen4-35B 的专家权重保留在 SSD 上，常用专家驻留 RAM 缓存，通过自定义 Metal 内核直接在发布权重上计算，不经再量化。提供 Mac 应用（dmg 安装包）与 CLI/本地 API 服务器三种使用方式，支持接入 OpenCode、Claude Code 等编码代理客户端。README 标注项目为实验性，解码速度在 8 GB M2 上实测约 5.3 tokens/s，MMLU 与 llama.cpp 存在小幅精度差。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从 SSD 流式读取专家权重，在 8 GB Mac 上运行 36.81 GB 的 Qwen4-35B GSQ 文件
- 提供 OpenAI 与 Anthropic 兼容的本地 API 服务器，可接入编码代理客户端
- 提供 dmg 签名公证的 Mac 应用、独立 CLI 与 API 服务器三种使用方式
- 启动时按当前可用内存自动调整专家缓存与上下文长度

## 适用场景

- 在低内存 Mac 上本地运行大模型进行对话
- 为本地编码代理提供本地推理后端
- 离线环境下使用 --offline 模式聊天

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Run large language models on Macs with limited RAM.
> L43: |**Agents and apps**|Start the local API server and connect OpenCode, Claude Code, Codex CLI or another compatible 
> L151: Lowen combines four techniques to run the published Qwen4 weights on an 8 GB Mac.

## 星数曲线

```mermaid
xychart-beta
    title "ferdinandobons/lowen 星数(近 8 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 20 --> 36
    line [21, 22, 23, 24, 25, 30, 35, 35]
```

2026-12-17 21 → 2027-01-02 35（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7840fe66fdcc` · [字段定义](../../DATASET.md)*
