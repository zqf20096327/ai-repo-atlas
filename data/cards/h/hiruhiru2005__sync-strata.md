# hiruhiru2005/sync-strata

⭐ 163 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/hiruhiru2005/sync-strata) · 个人维护

**一键在家用 PC 上本地运行 Qwen 系大模型的聊天应用**

将 Qwen3.8-Flash-Next 的 Sync-XS/S/M/L 量化版与 Qwen4-35B-A3B 重新量化版（Melc-L）打包为 Windows/Linux 桌面应用，引擎为 Strata 的 fork。安装程序检测 GPU 并下载匹配引擎，按内存自动选模型，提供桌面端、手机扫码、命令行 dsh 及 OpenAI/Anthropic 兼容 API 四种使用方式。支持尾部专家跳过、上下文长度与 KV 量化等 auto 设置；与上游 Strata 及 llama.cpp 的格式不兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Windows/Linux 一键安装，按 GPU 自动下载匹配引擎
- OpenAI 兼容 /v1/chat/completions、/v1/responses 与 Anthropic 兼容 /v1/messages API
- 按已装 RAM 自动选择 Sync-XS/S/M/L 或 Melc-L 模型
- 同 Wi-Fi 手机扫码连接（3 分钟一次性通行码），外部访问走 Tailscale

## 适用场景

- 在单张消费级显卡的家用电脑上本地跑大模型聊天
- 在手机上通过局域网访问家里 PC 的本地模型
- 用 OpenAI 兼容 API 接入自己的本地推理端点

## 场景标签

`推理引擎` `模型量化` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: Sync-Strata runs Qwen3.8-Flash-Next (a 125B MoE model) and Qwen4-35B-A3B on a single home PC.
> L7: A chat app (dsh) comes with the engine, and you can use it from the desktop app, your phone, the command line or an 
> L64: - **Desktop app**: from the desktop icon. When you close the window you can choose "close the app only", "close the

## 星数曲线

```mermaid
xychart-beta
    title "hiruhiru2005/sync-strata 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 67 --> 171
    line [75, 85, 88, 99, 110, 115, 118, 120, 124, 126, 133, 137, 139, 142, 143, 144, 145, 147, 148, 152, 158, 160, 161, 162, 163, 163]
```

2026-11-21 75 → 2026-12-20 163（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `445987886f0a` · [字段定义](../../DATASET.md)*
