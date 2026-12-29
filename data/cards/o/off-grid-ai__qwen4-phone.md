# off-grid-ai/qwen4-phone

⭐ 149 · C · 推送 2026-12-15 · [GitHub](https://github.com/off-grid-ai/qwen4-phone) · [官网](https://huggingface.co/off-grid-ai/qwen4-35b-a3b-phone) · 个人维护

**把闲置 Android 手机变成可远程访问的本地 AI 推理服务器**

该项目提供在 2020 年前后 Android 手机上运行 Qwen4-35B-A3B 的推理引擎与配套脚本：C 引擎在手机 CPU 上以投机解码运行 2-bit 量化的 MoE 模型，热专家驻留约 8 GB RAM。使用方式是把仓库交给任意可执行 shell 的编程 agent（遵循 AGENTS.md），由其完成手机检测、root 引导、模型下载校验、按 RAM 调整专家数、启动 :8080 聊天服务并配置 Tailscale 远程访问。需解锁 bootloader 并 root；提供 OpenAI 兼容接口、图片理解与工具调用，附基准结果与逐问日志。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C 引擎在手机 CPU 上运行 Qwen4-35B-A3B，含投机解码，约 8 GB RAM
- OpenAI 兼容 API（/v1）、图片理解、工具调用、无 32K 上限的长上下文
- 由编程 agent 按 AGENTS.md 自动完成检测、root 引导、下载校验与服务启动
- 附基准数据（GSM8K/MMLU/HumanEval 等）及 1,462 条回答的重复循环统计

## 适用场景

- 把抽屉里的旧手机变成无订阅、无云端的私人 AI 服务器
- 通过 Tailscale 从笔记本或其他设备远程访问手机上的模型
- 给讲 OpenAI API 的应用接入本地手机端推理后端
- 复现或核查其基准数字（bench/results 与日志公开）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L43: Any coding agent that can run a shell works, like Claude Code or Codex. It follows AGENTS.md and takes you
> L58: You end up with your own chat page at `http://<your-phone>:8080`, plus an OpenAI-compatible address at
> L70: - An Android phone from about 2019 on, with 10 GB of RAM or more and about 30 GB free. 12 GB of RAM gets you the No

## 星数曲线

```mermaid
xychart-beta
    title "off-grid-ai/qwen4-phone 星数(近 14 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 39 --> 159
    line [49, 53, 60, 68, 71, 76, 83, 110, 127, 139, 142, 144, 149, 149]
```

2026-12-16 49 → 2026-12-29 149（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `845e5f56d261` · [字段定义](../../DATASET.md)*
