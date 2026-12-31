# drawthingsai/local-code-community

⭐ 207 · C · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/drawthingsai/local-code-community) · [官网](https://getlocalcode.app) · 组织维护

**Mac/iPad/iPhone 上的本地 AI agent 应用，含推理引擎与编程工具**

用 Swift 编写的 Apple 平台私有 AI agent 应用：集成 Apple Silicon 上的 LLM 推理引擎、按模型调优的编码 harness，以及内置 Python、Node.js、shell 的 agent 运行时。任务与对话线程持久化、可恢复生成、支持中途改向、上下文缓存落盘。设备端离线运行量化模型，也可接 Anthropic、OpenAI、OpenRouter 或 OpenAI 兼容云端模型。Agent 工具运行在应用沙箱内，只能访问用户允许的文件夹。通过 getlocalcode.app 下载安装，仓库为应用与命令行工具源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Apple Silicon 上的 LLM 推理引擎，支持设备端离线运行量化模型
- agent 运行时内置 Python、Node.js、shell、Lean/Z3、LibreOffice、FFmpeg 等工具
- 大模型权重流式加载：内存中保留常用专家，其余从磁盘读取
- 支持 MCP 服务器连接、WebKit 浏览器驱动、Draw Things CLI 图像视频生成

## 适用场景

- 在 Mac 上离线运行 agent 分析数据、绘图、写文档和幻灯片
- 用内置 Python/Node.js/shell 沙箱让 agent 完成软件开发任务
- 让 agent 通过浏览器和办公工具处理网页与文档工作流
- 在 iPad/iPhone 上以较小量化模型运行本地 agent

## 场景标签

`编码 Agent` `推理引擎` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L3: Local Code is a private AI agent for Mac, iPad and iPhone, written mostly in Swift. It puts three things in one app:
> L5: With an on-device quasi-frontier model, such as DeepSeek 4.1 Flash 1214, inference runs on your device and works off
> L52: Local Code doesn't run the agent's commands as separate programs on your computer. The shell, the language runtimes

## 星数曲线

```mermaid
xychart-beta
    title "drawthingsai/local-code-community 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 180 --> 209
    line [182, 183, 184, 187, 188, 191, 192, 194, 195, 196, 197, 198, 200, 201, 206, 207, 207]
```

2026-12-02 182 → 2026-12-31 207（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8e7bb6e5a347` · [字段定义](../../DATASET.md)*
