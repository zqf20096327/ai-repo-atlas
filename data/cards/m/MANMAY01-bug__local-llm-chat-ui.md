# MANMAY01-bug/local-llm-chat-ui

⭐ 12 · CMake · MIT · 推送 2026-12-12 · [GitHub](https://github.com/MANMAY01-bug/local-llm-chat-ui) · 个人维护

**便携 Windows exe：运行本地 GGUF 模型的浏览器聊天/Agent 界面**

单个便携 Windows 可执行文件，用户自带 .gguf 模型权重：启动 exe 后选择模型文件，程序将模型载入 RAM/VRAM，在 127.0.0.1 起本地 HTTP 服务并向浏览器提供 Agent 工作区界面。v1.1.0 从纯聊天窗口改为 Agent 架构，支持多步指令执行、工具调用、参数滑杆调节（Temperature/Top-P/Top-K/Context/Seed）与实时 tok/s 遥测。无安装步骤、无默认模型、无云推理；需 Windows 10 22H2+/11 x64，ARM64 不支持；运行需同目录放置 gup.xml 与 libcurl.dll。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个便携 exe，无需安装，自带模型文件即可运行
- 本地 HTTP 服务绑定 127.0.0.1，浏览器界面通过 fetch() 通信
- Agent 模式：多步任务执行、系统提示词/人设、实时 tok/s 与延迟遥测
- 按 VRAM/RAM 给出 GGUF Q4_K_M 模型尺寸对照表

## 适用场景

- 离线环境下运行本地 GGUF 模型进行对话和 Agent 任务
- 不想装运行时或配 API key，双击 exe 直接使用本地模型
- 隐私敏感场景：数据不出本机的模型推理

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L15: A **single portable Windows executable** that launches an autonomous AI agent right in your web browser.
> L76: - The `.exe` loads the model into RAM/VRAM, exposes a local HTTP API on `127.0.0.1`, and serves the agent interface
> L82: You bring the model — the program doesn't download anything and ships with no default. Any **GGUF** file works, but

## 星数曲线

```mermaid
xychart-beta
    title "MANMAY01-bug/local-llm-chat-ui 星数(近 10 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 247
    line [223, 224, 225, 226, 212, 20, 10, 11, 12, 12]
```

2026-12-13 223 → 2026-12-31 12（-211）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `376cd4f50d68` · [字段定义](../../DATASET.md)*
