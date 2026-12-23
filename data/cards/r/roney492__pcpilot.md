# roney492/pcpilot

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/roney492/pcpilot) · [官网](https://roney492.github.io/pcpilot/) · 个人维护

**Windows/Ubuntu 本地离线 AI 助手：自然语言操控与诊断 PC**

单文件桌面应用，用户用自然语言让 PC 执行关机/定时、开关应用、调音量等操作，或诊断卡顿、断网、崩溃原因，并以彩色卡片呈现系统实测数据。本地运行 Qwen2.5-1.5B-Instruct（llama.cpp，CPU，约 1GB 模型），模型只能从固定白名单中选一个动作，代码层二次校验且每次操作前弹卡确认；默认完全离线、无遥测，可选 Ask Claude 功能需用户自备 Anthropic key。限制：仅英文、一次只处理一个请求、1.5B 模型偶有选错动作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 GGUF 模型（Qwen2.5-1.5B，llama.cpp）CPU 推理，完全离线运行
- 动作白名单 + 强制输出格式 + 代码校验，任何操作前弹确认卡
- 读取 CPU/内存/磁盘/崩溃日志/网络实测数据，输出彩色诊断卡片
- Windows 单 exe 无需安装，Ubuntu 提供 .deb，可选语音输入包

## 适用场景

- 在无网/隔离网络环境中用自然语言操作 PC
- 排查电脑卡顿、断网、应用崩溃的原因
- 让不熟悉系统设置的人完成定时关机、调音量等操作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L4: **A tiny AI that lives on your computer. No cloud, no account, no setup wizard.**
> L84: You type a request, a small local model picks one action from a fixed list, you confirm, Windows does it. Cancel an
> L137: Built with egui, llama.cpp and the Qwen2.5-1.5B-Instruct model (Apache-2.0). The optional voice pack uses Moonshin

## 星数曲线

```mermaid
xychart-beta
    title "roney492/pcpilot 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2f2879a04794` · [字段定义](../../DATASET.md)*
