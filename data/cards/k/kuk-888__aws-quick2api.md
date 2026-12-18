# kuk-888/aws-quick2api

⭐ 141 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/kuk-888/aws-quick2api) · 个人维护 · 中文 README

**自托管网关：把自有 AWS Quick 账号适配为 OpenAI/Anthropic 标准 API**

Node.js + TypeScript 编写的自托管 API 网关，将个人自有 AWS Quick 账号转换为 OpenAI（Chat/Responses）与 Anthropic（Messages）双协议标准接口，供 Claude Code、Codex CLI、Cursor 等编程客户端直接接入。内置 Web 管理台提供网页 OAuth 授权入池、账号池分组调度、子密钥权限管控、多账号故障切换与 PII 脱敏。提供 quick-fast/balanced/smart 多档位路由与实验性 Opus 5.5 任务流通道；不支持 Embeddings、文生图、TTS 与音频。README 声明与 AWS/Anthropic 无官方关联，仅限自有账号使用。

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

- 同时提供 OpenAI 与 Anthropic 双协议标准接口，支持流式、工具调用与联网搜索
- Web 管理台 2 步网页 OAuth 授权（90 天自动续期）与浏览器 Cookie 导入
- 账号池余量感知/最少并发/轮询调度，401/429 等错误自动切换账号
- 子密钥权限/并发管控与上游账号 PII 流式脱敏

## 适用场景

- 让 Claude Code、Cursor 等客户端通过自有 AWS Quick 账号使用标准 API
- 多账号池化调度并在限流或失效时自动切换
- 团队内通过子密钥做权限与并发管控

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **自托管 AWS Quick 的 OpenAI & Anthropic 双协议 API 网关**
> L5: 将本人合法自有的 AWS Quick 账号适配为标准 API，开箱对接 Claude Code / Codex CLI / Cursor / Cherry Studio，支持 Sonnet 5.5 与实验性 Opus 5.5 任务流
> L27: |**双协议 API 兼容**|同时提供 OpenAI（Chat / Responses）与 Anthropic（Messages）标准接口，支持流式输出、工具调用、深度思考、联网搜索与多图 / PDF 解析。|

## 星数曲线

```mermaid
xychart-beta
    title "kuk-888/aws-quick2api 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 125 --> 142
    line [126, 131, 133, 136, 139, 141]
```

2026-12-10 126 → 2026-12-18 141（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `558010971026` · [字段定义](../../DATASET.md)*
