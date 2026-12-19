# f1shyondrugs/metis

⭐ 17 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/f1shyondrugs/metis) · [官网](https://metis.f1shy312.com) · 个人维护

**自托管的 AI Agent 工作台：会话、工具、浏览器与记忆一体化**

以 Next.js/TypeScript 构建的自托管应用，将对话组织为持久工作区：Agent 运行时（流式响应、工具调用、运行取消与恢复）、工作区（计划、画布、笔记、记忆、终端）、带认证的浏览器会话控制、语音输入转写、MCP 网关与远程客户端命令执行。安装器支持 Linux/macOS/Windows，提供 SHA-256 校验包与更新回滚；默认绑定 127.0.0.1，对外暴露需自行配置 TLS 反向代理；凭据加密存储，需设置 AI_CHAT_SECRETS_KEY。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 网关：发现、注册并调用本地/远程 MCP 服务器，支持工作流与自动化
- 多 Provider 接入：OpenAI、Anthropic、Google、xAI、OpenRouter、Ollama 及 OpenAI 兼容端点
- 浏览器控制：认证会话下的标签、表单、点击、截图与视口控制
- 聊天与附件链接分享，可加密码保护并撤销访问

## 适用场景

- 自托管私有 Agent 环境，避免绑定单一模型供应商
- 让 Agent 操作浏览器完成表单填写、页面信息采集
- 通过 MCP 服务器扩展 Agent 的工具与自动化流程
- 团队内部署可分享、可管理的 AI 对话工作区

## 场景标签

`浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L17: > Metis AI is designed for people who want an agent workspace they can run,
> L38: |**Provider freedom**|OpenAI, Anthropic, Google, xAI, OpenRouter, Cursor, Codex, Claude Code, Ollama, Vertex/ADC an
> L39: |**MCP gateway**|Discover, register and call local or remote MCP servers, plus workflows, automations, web/document

## 星数曲线

```mermaid
xychart-beta
    title "f1shyondrugs/metis 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 10 --> 18
    line [11, 14, 15, 16, 17, 17]
```

2026-12-10 11 → 2026-12-19 17（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `aaef36e65f94` · [字段定义](../../DATASET.md)*
