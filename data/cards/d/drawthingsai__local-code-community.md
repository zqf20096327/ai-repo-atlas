# drawthingsai/local-code-community

⭐ 200 · C · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/drawthingsai/local-code-community) · [官网](https://getlocalcode.app) · 组织维护

**Mac/iPad/iPhone 上的本地私有 AI agent，内置推理引擎与工具沙箱**

以 Swift 为主的 macOS/iOS 应用源码仓库，将 Apple Silicon 上的 LLM 推理引擎、按模型调优的编码 harness 与内含 Python、Node.js、shell 的 agent 运行时集成在一个应用内。模型量化检查点由应用自行下载，支持离线推理；也可选用 Anthropic、OpenAI、OpenRouter 或 OpenAI 兼容服务器的云模型。agent 工具在 App Sandbox 内运行，只能访问用户允许的文件夹。应用从官网下载安装，本仓库提供源码与命令行工具。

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

- Apple Silicon 上的设备端推理，支持离线运行
- 沙箱内置 Python 3.14、Node.js 24、OSH shell、Lean 4、LibreOffice、FFmpeg 等工具
- 权重流式加载：检查点大于内存的 MoE 模型可部分驻留内存、其余从磁盘流式读取
- 支持技能扩展（.agents/skills）与 MCP 服务器连接

## 适用场景

- 在本地离线运行 agent 分析数据、生成图表、撰写文档和幻灯片
- 在沙箱内让 agent 构建、测试软件项目
- 用内置的图像/视频生成工具（Draw Things CLI）创建媒体内容
- 让 agent 通过 WebKit 浏览器操作需要 JavaScript 或登录的网站

## 场景标签

`编码 Agent` `AI 助手` `视频生成` · 领域:编码与开发

## 证据(README 行号)

> L3: Local Code is a private AI agent for Mac, iPad and iPhone, written mostly in Swift. It puts three things in one app:
> L5: With an on-device quasi-frontier model, such as DeepSeek 4.1 Flash 1017, inference runs on your device and works off
> L52: Local Code doesn't run the agent's commands as separate programs on your computer. The shell, the language runtimes

## 星数曲线

```mermaid
xychart-beta
    title "drawthingsai/local-code-community 星数(近 17 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 176 --> 202
    line [178, 179, 181, 182, 183, 184, 187, 188, 191, 192, 194, 195, 196, 197, 198, 200, 200]
```

2026-11-26 178 → 2026-12-25 200（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6c517514cda7` · [字段定义](../../DATASET.md)*
