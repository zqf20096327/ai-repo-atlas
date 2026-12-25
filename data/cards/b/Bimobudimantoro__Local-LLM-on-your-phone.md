# Bimobudimantoro/Local-LLM-on-your-phone

⭐ 8 · Shell · 推送 2026-12-15 · [GitHub](https://github.com/Bimobudimantoro/Local-LLM-on-your-phone) · 个人维护

**在 Android 手机 Termux 上离线运行本地 LLM agent 的安装套件**

面向 Android 手机的本地 LLM agent 部署套件：通过 Termux 运行 Pi agent 与本地模型服务（Qwen3.6-35B-A3B 经 llama-server、Gemma 4 E4B），提供 install.sh 一键安装、启动/停止/重启/状态脚本、调参脚本与测速记录；含可选 Telegram 守护进程远程下发任务。实测设备为一台 iQOO 11（骁龙 8 Gen 2、16 GB RAM），约需 30 GB 存储空间；其他机型未经测试，息屏行为未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- install.sh 一键完成依赖、Pi、模型下载与 SHA-256 校验，支持断点续传
- bin/ 脚本集：启动、停止、状态检查与单变量调参记录
- Qwen 32768 上下文 9.45 tok/s，Gemma 支持文本/图像/音频输入
- 可选 Telegram 守护进程，仅接受 OWNER_ID 命令并做 git 检查点

## 适用场景

- 在 Android 手机上完全离线运行带工具调用的 AI agent
- 用 Telegram 远程给手机上的本地 agent 下发任务
- 在本地模型上测试不同的推理速度调参组合

## 场景标签

`推理引擎` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7:  Give it a task. It starts working with tools, tests the result, and reports back with evidence. No cloud API. No tu
> L86: |Agent|Pi in Termux with read, write, edit, bash, grep, find, and ls tools|
> L87: |Main brain|Qwen3.6-35B-A3B phone GGUF through a patched smolmaxxing llama-server on port `8090`|

## 星数曲线

```mermaid
xychart-beta
    title "Bimobudimantoro/Local-LLM-on-your-phone 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-21", "2026-12-25"]
    y-axis "stars" 4 --> 9
    line [5, 7, 8, 8]
```

2026-12-17 5 → 2026-12-25 8（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `9755755c0a92` · [字段定义](../../DATASET.md)*
