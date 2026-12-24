# Rikinshah787/open-skydive

⭐ 47 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Rikinshah787/open-skydive) · [官网](https://rikinshah787.github.io/open-skydive/) · 个人维护

**macOS 实时语音控制计算机的开源 agent，可手机远程使用**

Rust 编写的 macOS（Linux 实验性）computer-use agent：用户通过语音或文字下达指令，程序读取屏幕、移动鼠标、点击与输入，并语音反馈；支持手机浏览器经 Tailscale 远程接入。默认配置为纯本地（Ollama + qwen3-vl），也可接入托管模型；实时通话功能需 Gemini 或 OpenAI API key。安全机制包括发送/支付/删除等操作前的 Approve/Cancel 审批、密码字段输入倒计时、破坏性命令拦截。单二进制架构，基准测试脚本可复现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 42 ms 端上 reflex 引擎：模型给定目标后本地感知与点击，不经模型往返
- 手机浏览器经 Tailscale 远程查看屏幕、语音通话与点击控制
- 42 ms 内裁决的 Jev 决策模型修正未命名控件的点击（可选，需 TypeSafe key）
- 支持 SKILL.md 格式技能（内置 12 个）与本地/远程 MCP 服务器工具扩展

## 适用场景

- 语音口述让 Mac 自动完成打开浏览器查天气、重命名截图等桌面任务
- 外出时用手机通过 Tailscale 远程操控家里 Mac 并审批风险操作
- 配置本地模型实现屏幕画面不出本机的私有自动化
- 通过 MCP 与自定义技能扩展 agent 可执行的任务范围

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L1: Open Skydive: tell your computer what to do, watch it happen. The app
> L3: **An open-source, real-time computer-use agent for macOS (Linux experimental), written in Rust. Run it from anywhere
> L50: **Run it for real.** The default setup is fully local, using Ollama:

## 星数曲线

```mermaid
xychart-beta
    title "Rikinshah787/open-skydive 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1 --> 51
    line [5, 17, 31, 34, 35, 38, 42, 44, 47]
```

2026-12-16 5 → 2026-12-24 47（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c52369d16044` · [字段定义](../../DATASET.md)*
