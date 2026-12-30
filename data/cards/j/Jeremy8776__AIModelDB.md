# Jeremy8776/AIModelDB

⭐ 14 · TypeScript · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/Jeremy8776/AIModelDB) · 个人维护

**AI 模型目录桌面应用：聚合多源模型元数据并校验**

基于 Electron/React 的桌面应用，将 Hugging Face、Civitai、OpenModelDB、OpenRouter 等 30 余个来源的模型、MCP 服务器与技能元数据聚合为本地数据库，支持按领域、许可证、商用条款等过滤，同步时保留手工编辑。可选启用 LLM 填补空白字段（OpenAI、Anthropic、Google、DeepSeek 或本地 Ollama）。内置本地 MCP 服务器，可让 Claude Code、Cursor 等 agent 检索、补全与校验记录，写入走审查队列与访问级别控制。三平台提供安装包，自动更新，API key 经系统密钥库加密。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 30 余来源的模型/MCP/技能元数据为单一数据库
- LLM 填补空白字段且不覆盖已有值，支持本地 Ollama
- 本地 MCP 服务器供 agent 检索、补全与校验记录
- agent 写入审查队列、只读连接与 OAuth 2.1+PKCE 登录

## 适用场景

- 集中管理跨 Hugging Face、Civitai 等来源的模型目录
- 批量筛选支持商用许可证的模型
- 让本地 agent 自动补全并校验模型元数据记录

## 场景标签

 · 领域:AI 开发工具/模型管理

## 证据(README 行号)

> L5:  The registry and directory for AI models, providers, capabilities, and ecosystem metadata
> L36: |**AI Model DB**|Registry and directory for models, providers, capabilities, MCP servers, skills, and install metad
> L155: Your own AI agents can read the database and fill its gaps. Turn it on in **Settings > Agent Access**. The app the

## 星数曲线

```mermaid
xychart-beta
    title "Jeremy8776/AIModelDB 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-30"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-01 13 → 2026-12-30 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `8fed711b928e` · [字段定义](../../DATASET.md)*
