# Rikinshah787/open-skydive

⭐ 55 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Rikinshah787/open-skydive) · [官网](https://rikinshah787.github.io/open-skydive/) · 个人维护

**语音+屏幕驱动的开源实时 computer-use agent，macOS 为主**

用 Rust 编写的实时 computer-use agent：截取屏幕、接收语音或文字指令，由所选模型决策并执行点击、打字等操作，再语音回复；内置端上 reflex 引擎处理快速反应，不等待模型往返；本地 Ollama 模型路径下屏幕数据不出本机，托管模型则截图发送给对应服务商；发送/支付/删除等操作前等待用户批准；支持经 Tailscale 从手机浏览器远程操控、SKILL.md 格式技能与 MCP server 扩展工具；默认平台 macOS 12.3+，Linux 为实验性，Windows 处于早期阶段。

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

- 实时语音+屏幕视频接入 Gemini Live / OpenAI Realtime
- 端上 reflex 引擎（约 42 ms 反应），无需模型往返
- 默认全本地路径：Ollama + qwen3-vl，无需 API key
- 支持 SKILL.md 技能与 MCP server（stdio/HTTP）扩展

## 适用场景

- 用语音让电脑执行查天气、重命名截图等操作
- 通过手机浏览器远程查看并操控自己的 Mac
- 本地模型路径下保持屏幕数据不出本机
- 接入 MCP server 扩展文件系统等工具能力

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: **An open-source, real-time computer-use agent for macOS (Linux experimental, Windows early), written in Rust. Run i
> L4: Talk or type. It sees your screen, clicks, types and talks back, and you can run it from your phone.
> L53: **Run it for real.** The default setup is fully local, using Ollama:

## 星数曲线

```mermaid
xychart-beta
    title "Rikinshah787/open-skydive 星数(近 13 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 60
    line [5, 17, 31, 34, 35, 38, 42, 44, 47, 50, 52, 53, 55]
```

2026-12-16 5 → 2027-01-01 55（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `572dc33efb8e` · [字段定义](../../DATASET.md)*
