# manurueda/dardo

⭐ 237 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/manurueda/dardo) · [官网](https://heydardo.com) · 个人维护

**Rust 编写的 macOS 语音操控电脑的开源 agent**

Dardo 是一个在本地运行的语音控制 agent：麦克风语音经本地转录模型（Cohere Transcribe Nano，481 MB）转成文字，由用户已有的 Claude/ChatGPT 订阅、API key 或本地模型进行推理，再以真实点击与按键操作 Mac 界面。支持一次下达多项任务、Esc 两下 50 毫秒内停止、14 种语言即时命令。限制：macOS 上仅能语音输入（无键盘输入），任务消耗用户订阅的用量额度，官方测试 30 个口头任务完成 27 个。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地语音转录（Cohere Transcribe Nano，单句 58 ms），语音不离开本机
- 通过用户自己的 Claude Code/ChatGPT 订阅、API key 或本地模型（Ollama/vLLM）推理
- Esc 双击 50 毫秒内停止所有操作，支持任务队列与恢复
- 单个 Rust 程序，59 MB，无服务器、无账号、无开放端口

## 适用场景

- 语音口述让 Mac 打开应用、翻页、点按钮
- 让 agent 代为查日历、回邮件、找车次并加入日历
- 持续监听场景（如每 10 分钟检查某人有否回复）

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Dardo is an agent for your computer that you control by talking.
> L34:  It thinks with the Claude or ChatGPT plan you already have, an API key, or a model of your own.
> L195: Claude Code with Sonnet 5.6 does the thinking, and Cohere Transcribe Nano writes down what you say, on your Mac. A

## 星数曲线

```mermaid
xychart-beta
    title "manurueda/dardo 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 13 --> 242
    line [32, 158, 172, 187, 203, 216, 220, 223, 223]
```

2026-12-24 32 → 2027-01-02 223（+191）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3c9720d108ea` · [字段定义](../../DATASET.md)*
