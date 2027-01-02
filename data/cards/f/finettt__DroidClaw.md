# finettt/DroidClaw

⭐ 41 · Java · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/finettt/DroidClaw) · [官网](https://finett.undo.it/droidclaw) · 个人维护

**在手机上完整运行的 Android 个人 AI agent 助手**

以原生 Android/Java 应用运行的个人 AI 助手，无需 root，不需要下载庞大的 Node.js 构建。内置 PRoot 运行的固定版本 Ubuntu 24.04 镜像，提供带 apt/pip 的设备端 shell；agent 沙箱化文件系统，支持本地或经 SSH 在远程主机执行命令，可控制设备（打开应用、点击/滑动/读 UI 树）、读写日历，支持从经审核的 JSON 文件扇出到多个子 agent 的 workflow。用户可自选接入 OpenAI、Anthropic API 及 OpenRouter、Moonshot、Fireworks、llama.cpp、vLLM 等 provider。安装方式为 releases 页下载或自行克隆构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PRoot 无 root 运行固定版 Ubuntu 镜像，设备端真实 shell（apt/pip）
- 接入 OpenAI/Anthropic API，支持 OpenRouter、Moonshot、Fireworks、llama.cpp、vLLM 等 provider
- 设备控制（打开应用、屏幕点击/滑动/读 UI 树）与日历管理
- 经审核的 JSON workflow 扇出到多个子 agent，含 scoped tools 与内容绑定审批

## 适用场景

- 无额外硬件时把手机变成可执行 shell 命令的 agent 设备
- 让 agent 在沙箱内完成文件操作、应用操作与日历管理
- 通过配置接入自己偏好的模型 provider

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10: **DroidClaw** is a personal AI assistant that runs on your phone **without root**, as a native Android/Java app. Yo
> L14: You can connect any provider/model to the app. It supports both the OpenAI and Anthropic APIs, so you can easily st
> L50: - **On-device Linux:** A pinned Ubuntu image (PRoot, no root) gives the agent a real shell with `apt` and `pip`. Se

## 星数曲线

```mermaid
xychart-beta
    title "finettt/DroidClaw 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-17", "2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 38 --> 42
    line [40, 39, 40, 41, 41]
```

2026-12-04 40 → 2027-01-02 41（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f7023d5b338a` · [字段定义](../../DATASET.md)*
