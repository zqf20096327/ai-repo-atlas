# drawthingsai/local-code-community

⭐ 200 · C · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/drawthingsai/local-code-community) · [官网](https://getlocalcode.app) · 组织维护

**Mac/iPad/iPhone 上的本地 AI agent 应用，端侧推理+沙盒工具**

以 Swift 编写的本地 AI agent 应用，内置三部分：面向 Apple Silicon 的 LLM 推理引擎、按模型调优的编码 harness、集成 Python/Node.js/shell 等工具的 agent 运行时。模型量化检查点随应用下载，支持离线推理，也可接入 Anthropic/OpenAI/OpenRouter 或 OpenAI 兼容云端模型。agent 命令运行在 App Sandbox 内，仅能访问用户授权的工作区文件夹。提供持久化任务、可恢复生成、中期转向与磁盘上下文缓存等机制；应用从 getlocalcode.app 下载，本仓库为源码。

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

- 内置 Apple Silicon LLM 推理引擎，支持离线运行与权重流式加载（内存不足时从磁盘流式读取专家权重）
- 沙盒内集成 Python/Node.js/shell/LibreOffice/FFmpeg/WebKit 浏览器等工具，agent 可完成数据分析、文档、视频生成等任务
- 支持 draft model 投机解码与上下文磁盘缓存
- 可接入 Anthropic/OpenAI/OpenRouter 及 OpenAI 兼容服务器，并支持 MCP 服务器连接

## 适用场景

- 在 Mac 上离线运行 agent 完成数据分析、图表和文档制作
- 用本地模型进行代码编写与重构等编码任务
- 让 agent 在沙盒中生成/编辑图片和视频（Draw Things CLI）

## 场景标签

`编码 Agent` `数据分析` `图像生成` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L3: Local Code is a private AI agent for Mac, iPad and iPhone, written mostly in Swift. It puts three things in one app:
> L5: With an on-device quasi-frontier model, such as DeepSeek 4.1 Flash 1017, inference runs on your device and works off
> L52: Local Code doesn't run the agent's commands as separate programs on your computer. The shell, the language runtimes

## 星数曲线

```mermaid
xychart-beta
    title "drawthingsai/local-code-community 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 170 --> 202
    line [172, 178, 179, 181, 182, 183, 184, 187, 188, 191, 192, 194, 195, 196, 197, 198, 200]
```

2026-11-25 172 → 2026-12-24 200（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `53e81dd3424d` · [字段定义](../../DATASET.md)*
