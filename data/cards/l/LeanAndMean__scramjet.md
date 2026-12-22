# LeanAndMean/scramjet

⭐ 4 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/LeanAndMean/scramjet) · 个人维护

**终端里的 Rust 编码 agent：读代码、跑命令、改文件，可中途转向**

用 Rust 编写的单二进制终端编码 agent（scramjet）：读取项目代码、运行命令、编辑文件并汇报结果，会话可中途转向、排队请求、中断或回退到任意早先节点分支。命令是 Markdown 指令文件，按 next steps 链成工作流，支持子代理委派、Linux/macOS 沙箱（Bubblewrap/Seatbelt）、MCP 服务器、ACP 编辑器接入与 JSON 流式脚本输出。通过安装脚本装到 Linux/macOS/Windows，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话中途转向、排队、中断与回退分支（/tree、/resume）
- Markdown 命令链成工作流，/autopilot 自动执行推荐下一步
- 兼容 Claude Code 的插件、技能、命令与 .mcp.json 配置
- Bubblewrap/Seatbelt 沙箱与凭据隐藏，支持 ACP 编辑器托管

## 适用场景

- 在终端里让 agent 修测试、改代码、跑构建
- 把重复指令做成命令集，从 GitHub issue 走到发布
- 接入本地 Ollama/llama.cpp/vLLM 模型离线编码
- 在 Zed/PyCharm 等编辑器中通过 ACP 使用 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A coding agent for the terminal. You say what you want done in your project; it reads the code, runs commands, edits
> L7: It works with the models you have: an API key for Anthropic, OpenAI, Google Gemini or OpenRouter, a ChatGPT or GitHu

## 星数曲线

```mermaid
xychart-beta
    title "LeanAndMean/scramjet 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-12", "2026-12-22"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-07 3 → 2026-12-22 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `330429f59043` · [字段定义](../../DATASET.md)*
