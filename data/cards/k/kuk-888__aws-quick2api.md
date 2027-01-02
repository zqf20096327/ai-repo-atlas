# kuk-888/aws-quick2api

⭐ 147 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/kuk-888/aws-quick2api) · 个人维护 · 中文 README

**自托管网关：把 AWS Quick 账号适配为 OpenAI/Anthropic 标准 API**

Node.js + TypeScript 实现的自托管 API 网关，将用户自有 AWS Quick 账号适配为 OpenAI（Chat/Responses）与 Anthropic（Messages）双协议标准接口，支持流式输出、工具调用、深度思考与多图/PDF 解析。内置原生 Outpost MCP 工具引擎、quick-fast/balanced/smart 多档位路由（底层模型由上游服务端动态路由）、多账号调度与切号、子密钥权限管控，附带中英双语 Web 管理台与 2 步网页 OAuth 授权（90 天自动续期）。支持 Docker Compose 与源码运行；不支持 Embeddings、文生图、TTS、Whisper，采样参数上游不强制执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同时提供 OpenAI 与 Anthropic 双协议标准端点，支持流式、工具调用、深度思考
- 原生 Outpost MCP 工具引擎，支持真并行调用与同连接 tool_result 续传
- 多账号调度（quota-aware/least-busy/round-robin）与 401/429 等错误自动切号
- Web 管理台支持 OAuth 授权、账号池分组、子密钥管控与一键热更新

## 适用场景

- 让 Claude Code、Codex CLI、Cursor 等客户端直接使用自有 AWS Quick 账号
- 多账号池化管理配额并自动故障切换
- 给团队分发受限权限的网关子密钥

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **自托管 AWS Quick 的 OpenAI & Anthropic 双协议 API 网关**
> L5: 将本人合法自有的 AWS Quick 账号适配为标准 API，开箱对接 Claude Code / Codex CLI / Cursor / Cherry Studio，内置原生 Outpost MCP 工具引擎、多档位与实验性任务
> L27: |**双协议 API 兼容**|同时提供 OpenAI（Chat / Responses）与 Anthropic（Messages）标准接口，支持流式输出、工具调用、深度思考、联网搜索与多图 / PDF 解析。|

## 星数曲线

```mermaid
xychart-beta
    title "kuk-888/aws-quick2api 星数(近 14 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 124 --> 150
    line [126, 131, 133, 136, 139, 141, 142, 144, 145, 146, 147, 148, 147, 147]
```

2026-12-10 126 → 2027-01-02 147（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d63efbeea33f` · [字段定义](../../DATASET.md)*
