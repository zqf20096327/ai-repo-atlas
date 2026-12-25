# ayman3000/rak

⭐ 5 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ayman3000/rak) · 个人维护

**5MB 单二进制终端编码 agent：读项目、改文件、跑命令**

用 Rust 编写的终端编码 agent：接收任务后读取项目、编辑文件、运行命令，默认每次修改前请求确认。单个二进制约 5MB，支持 OpenAI（API key 或 ChatGPT 登录）、Gemini、Anthropic、Ollama、llama.cpp、OpenRouter 等后端，任意 OpenAI 兼容服务器可通过 --base-url 接入。含 MCP 服务器接入、自定义工具脚本、多 agent 协作（builder/reviewer）、代码地图与上下文压缩。当前为早期 alpha，仅支持 Linux 与 macOS，Windows 尚未支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制约 5MB，Linux/macOS 预编译，另有 cargo 源码安装
- 多 provider 支持：OpenAI/ChatGPT 登录、Ollama、llama.cpp、OpenRouter 等，故障时自动回退
- 每次编辑和命令默认等待用户确认后执行
- 支持 MCP 服务器、自定义工具脚本与双 agent 协作（builder/reviewer）

## 适用场景

- 在终端里让 agent 完成修 bug、补测试等编码任务
- 通过本地 Ollama 模型离线使用编码 agent
- 在 Raspberry Pi 等 ARM 小设备上运行 agent（模型跑在别处）
- 双终端 builder/reviewer 让两个 agent 相互检查代码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: **rak is a coding agent for the terminal.** You give it a task; it reads your project, edits files, runs commands, 
> L106:  Any model Tested with OpenAI (an API key or your ChatGPT plan by signing in), Gemini, Anthropic, Ollama, Ollama C

## 星数曲线

```mermaid
xychart-beta
    title "ayman3000/rak 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-23 5 → 2026-12-25 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `267572f2213f` · [字段定义](../../DATASET.md)*
