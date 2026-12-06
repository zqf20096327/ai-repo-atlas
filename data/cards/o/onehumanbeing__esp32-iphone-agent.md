# onehumanbeing/esp32-iphone-agent

⭐ 5,898 · Swift · MIT · 推送 2026-12-05 · [GitHub](https://github.com/onehumanbeing/esp32-iphone-agent) · [官网](https://manina.ai/llm?ref=github) · 个人维护 · 中文 README

**用 $7 ESP32 让 AI 模型操作真实 iPhone**

开源 AI 代理项目：通过 ESP32-S3 开发板接收 iPhone 的 AirPlay 屏幕镜像作为视觉输入，再经 USB/蓝牙 HID 注入点击与滑动，使 OpenAI 兼容的视觉模型能在真机上执行任务，无需 Mac、开发者账号或越狱。配套 TestFlight/Play 分发的 ESP32 Agent 应用（闭环规划-执行-校准），并提供 npm 包 esp32agent 作为 MCP 服务器/CLI，供 Claude Code、Cursor 等编码代理无线驱动真机，另有 Midscene 适配器做端到端测试。项目同时发布 Manina-4B 系列定位模型权重与 arXiv 论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ESP32-S3 板载 AirPlay 接收（H.264 TCP :7201）+ USB/蓝牙 HID 注入
- 兼容任意 OpenAI-compatible 视觉端点（vLLM/SGLang/llama.cpp/Ollama/云 API）
- npm 包 esp32agent 提供 MCP 服务器，可从电脑经蓝牙/Wi-Fi 驱动真机
- 发布 Manina-4B-HD/Lite 模型权重，附 arXiv 论文与 HuggingFace Demo

## 适用场景

- 让 AI 代理在真机 iPhone 上自动完成 App 内任务（如课程学习）
- 无需 Mac/Xcode/越狱的 iPhone 自动化
- 用 Midscene 在真机上跑自然语言端到端测试
- 通过 MCP 从编码代理控制一台真实手机

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16:  An AI agent that uses a real iPhone like a person.
> L53: - **Audio & long runs.** On-device AirPlay audio transcription for listening/voice prompts (how it works), built-in
> L126: Drive a real iPhone from your computer over Bluetooth or Wi-Fi (`esp32agent net join`) via `esp32agent` (board fw 

## 星数曲线

```mermaid
xychart-beta
    title "onehumanbeing/esp32-iphone-agent 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 3551 --> 6111
    line [4191, 3764, 4681, 4809, 4850, 4888, 4911, 4950, 4990, 5027, 5067, 5106, 5158, 5189, 5227, 5276, 5340, 5361, 5416, 5458, 5566, 5699, 5796, 5847, 5880, 5898]
```

2026-11-02 4,191 → 2026-12-06 5,898（+1,707）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c5f79e528f9f` · [字段定义](../../DATASET.md)*
