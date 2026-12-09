# woai3c/x-code-cli

⭐ 50 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/woai3c/x-code-cli) · 个人维护 · 中文 README

**模型无关的编码 agent 命令行工具，供开发者接入多种 LLM**

以 npm 分发的编码 agent CLI：内置文件读写、shell 执行、代码搜索、子代理（explore/plan/worker/goal-verifier）、计划模式、目标循环与会话分支/压缩/记忆等机制，支持 MCP（stdio+HTTP/OAuth）、插件与 SKILL.md 技能扩展。模型接入与 Claude Code 兼容的插件/技能格式互通。使用要求 Node.js >= 22，凭 API key 或 ChatGPT 登录鉴权；ChatGPT 凭据当前以明文文件存储，keyring 尚未实现。项目声明为独立开源项目，与 Anthropic 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /model 目录接入 Anthropic、OpenAI、DeepSeek、Qwen、Gemini、Grok、GLM、Kimi 等模型家族
- OpenAI 兼容端点逃生通道（vLLM/OpenRouter/内部网关，custom:<model-id>）
- 4 个内置子代理与 /goal 执行-验证-修复循环
- 本地 whisper.cpp 音频转录与本地 PDF 处理，原始文件字节不上传

## 适用场景

- 在终端里用自然语言驱动 agent 重构、检索与解释代码
- 复用已有的 Claude Code 插件、技能与 MCP 服务器
- 通过 OpenAI 兼容端点接入自建或本地模型服务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A model-agnostic coding agent CLI with Claude Code-compatible extensions.**
> L20: **Complete agent runtime** — More than a chat wrapper: it covers planning, execution, memory, context management, a
> L198: - **MCP integration** — stdio + HTTP (with OAuth), `/mcp` management, server tools merge into agent toolset

## 星数曲线

```mermaid
xychart-beta
    title "woai3c/x-code-cli 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-15", "2026-12-09"]
    y-axis "stars" 48 --> 51
    line [49, 50, 50]
```

2026-11-10 49 → 2026-12-09 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `832aac42cc59` · [字段定义](../../DATASET.md)*
