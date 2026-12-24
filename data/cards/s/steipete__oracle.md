# steipete/oracle

⭐ 4,080 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/steipete/oracle) · [官网](https://askoracle.sh) · 个人维护

**把提示词与所选文件打包发给 LLM 并保存回答的 CLI/MCP 工具**

Oracle 是一个 CLI 与 MCP server：将提示词与用户选择的文件打包，通过 API 或已登录的浏览器会话发送给模型，并把回答保存为可回放的会话。支持 --file 组合文件/目录/glob/排除规则、token 预估、行号可引用的文本 bundle、多模型并行 panel 及逐模型用量与成本记录，后台运行长响应并支持 follow-up 追问。需 Node.js 24+；浏览器模式需安装 Chrome 并完成一次性登录；API 模式需配置对应 provider 的密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- --render/--dry-run 可在无凭据、无网络请求下预览 prompt 与文件 bundle
- API 模式接入 OpenAI、Azure OpenAI、Anthropic、Gemini、xAI、OpenRouter 及兼容端点
- 会话持久化于 ~/.oracle/sessions，支持后台完成、重放与 --followup 追问
- --models 一次运行多模型并记录逐模型用量、成本与部分失败

## 适用场景

- 把代码文件打包发给 GPT/Claude 做审查或竞态审计
- 利用已登录的 ChatGPT/Gemini 浏览器会话免密钥提问
- 通过 MCP 把模型调用集成进 Claude Code、Cursor 等 agent 客户端

## 场景标签

 · 领域:开发者工具/LLM 客户端

## 证据(README 行号)

> L11: Oracle is a CLI and MCP server that bundles a prompt with the files you select, sends the bundle through an API or 
> L68: API mode supports OpenAI, Azure OpenAI, Anthropic, Gemini, xAI, OpenRouter, and compatible endpoints. The API defau

## 星数曲线

```mermaid
xychart-beta
    title "steipete/oracle 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4071 --> 4087
    line [4072, 4076, 4077, 4076, 4077, 4080, 4081, 4084, 4083, 4085, 4086, 4085, 4084, 4083, 4084, 4083, 4084, 4082, 4080]
```

2026-11-25 4,072 → 2026-12-24 4,080（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `080f60044bb0` · [字段定义](../../DATASET.md)*
