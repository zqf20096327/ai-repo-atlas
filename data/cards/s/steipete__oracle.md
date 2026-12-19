# steipete/oracle

⭐ 4,083 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/steipete/oracle) · [官网](https://askoracle.sh) · 个人维护

**把项目文件打包发给 GPT/Claude/Gemini 做二次评审的 CLI**

Oracle 是一个 CLI 与 MCP 服务器：把提示词与选定的文件、目录或 glob 组成上下文包，通过 API 或登录的浏览器会话发送给 AI 模型，并把结果存为可回放、可追问的会话。面向需要第二个模型做评审的开发者与编码 agent。提供 API/browser/render 三种模式：API 模式需设置各家 provider 密钥；browser 模式经 Chrome 自动化使用已登录的 ChatGPT/Gemini；render 模式仅本地渲染上下文包，无需凭据。支持多模型并行评审、--followup 追问、后台会话，需 Node.js 24+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- --file 支持文件/目录/glob/排除项组合上下文，--render 本地预览无需凭据
- API 模式接入 OpenAI、Azure OpenAI、Anthropic、Gemini、xAI、OpenRouter 及兼容端点
- browser 模式经 Chrome 自动化复用已登录 ChatGPT/Gemini 会话
- 会话存于 ~/.oracle/sessions，支持后台完成、回放与 --followup 追问

## 适用场景

- 让第二个模型基于真实项目文件审查代码
- 在 CI 或脚本中通过 API 模式做自动化评审
- 把会话作为 MCP 服务器接入 Claude Code/Cursor 等 agent

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: Oracle is a CLI and MCP server that bundles a prompt with the files you select, sends that context to an AI model t
> L68: API mode supports OpenAI, Azure OpenAI, Anthropic, Gemini, xAI, OpenRouter, and compatible endpoints. The API defau

## 星数曲线

```mermaid
xychart-beta
    title "steipete/oracle 星数(近 21 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 4071 --> 4087
    line [4073, 4074, 4075, 4074, 4072, 4076, 4077, 4076, 4077, 4080, 4081, 4084, 4083, 4085, 4086, 4085, 4084, 4083, 4084, 4083, 4083]
```

2026-11-20 4,073 → 2026-12-19 4,083（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `0caf3348eda7` · [字段定义](../../DATASET.md)*
