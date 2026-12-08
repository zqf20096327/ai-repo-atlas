# drawthingsai/local-code-community

⭐ 191 · C · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/drawthingsai/local-code-community) · [官网](https://getlocalcode.app) · 组织维护

**Mac/iPad/iPhone 上的本地私有 AI agent，设备端运行大模型**

以 Swift 编写的应用，将 Apple Silicon 上的 LLM 推理引擎、按模型调校的编码 harness 与内置 Python/Node.js/shell 的 agent 运行时合并在一个应用中。Agent 可在用户指定的文件夹内完成数据分析、图表绘制、文档与幻灯片生成、软件开发等任务。模型量化检查点随应用下载，设备端推理可离线运行；也可选用 Anthropic、OpenAI、OpenRouter 或 OpenAI 兼容服务器的云端模型。工具在应用沙箱内运行，只能访问用户授权的文件夹。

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

- 内置 Apple Silicon LLM 推理引擎，支持离线设备端推理
- 内置 Python 3.14、Node.js 24、shell、Lean 4/Z3、LibreOffice、FFmpeg 等工具并运行于 App Sandbox
- 权重流式加载：检查点大于内存时按需从磁盘流式读取专家权重
- 支持持久任务线程、可续写生成、中途转向与磁盘化长上下文缓存

## 适用场景

- 在 Mac 上离线运行本地 agent 处理文件与写代码
- 让 agent 分析数据并生成图表、文档与幻灯片
- 在沙箱内用内置 Python/Node.js/shell 完成软件构建任务
- 接入云端模型或将请求发往 OpenAI 兼容服务器

## 场景标签

`数据分析` `编码 Agent` `推理引擎` `模型量化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Local Code is a private AI agent for Mac, iPad and iPhone, written mostly in Swift. It puts three things in one app:
> L5: With an on-device quasi-frontier model, such as DeepSeek 4.1 Flash 1017, inference runs on your device and works off
> L52: Local Code doesn't run the agent's commands as separate programs on your computer. The shell, the language runtimes

## 星数曲线

```mermaid
xychart-beta
    title "drawthingsai/local-code-community 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 120 --> 194
    line [126, 131, 136, 149, 155, 159, 163, 165, 169, 170, 171, 172, 178, 179, 181, 182, 183, 184, 187, 188, 188]
```

2026-11-08 126 → 2026-12-08 188（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5e49cc31f135` · [字段定义](../../DATASET.md)*
