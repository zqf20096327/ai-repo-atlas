# basketikun/claude2api

⭐ 227 · Go · MIT · 推送 2026-12-08 · [GitHub](https://github.com/basketikun/claude2api) · 个人维护 · 中文 README

**把 Claude.ai 账号池转为 OpenAI/Anthropic 兼容 API 的 Go 网关**

基于 Go 的 Claude.ai API 兼容网关与账号池服务：批量导入 Claude.ai 账号 sessionKey，自动轮询可用账号将模型能力以 OpenAI Chat Completions、Responses 和 Anthropic Messages 接口形式暴露给第三方客户端。支持流式输出、多轮对话、图片输入、Thinking、Tool Use、API Key 鉴权、调用日志与用量估算，附账号管理后台与官网镜像。通过 Docker Compose 一键部署；README 声明涉及对 Claude.ai 的逆向研究，上游接口或风控变化可致功能失效，仅供个人学习与非商业使用。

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

- 同时提供 OpenAI Chat Completions / Responses 与 Anthropic Messages 三种兼容接口
- 号池管理：批量导入账号、自动轮询、失败换号重试与定期巡检
- 调用日志与本地分词（cl100k_base）Token 用量估算，明确标注为估算值
- 后台支持中英文切换、出口代理、重试次数等运行时配置

## 适用场景

- 让只支持 OpenAI Base URL 的客户端接入 Claude.ai 账号
- 为 Claude Code、Codex CLI 配置自定义 API 地址联调
- 集中管理多个 Claude.ai 账号的额度与调用日志

## 场景标签

 · 领域:LLM 基础设施/API 网关

## 证据(README 行号)

> L3:  Claude2API 是一个基于 Go 开发的 Claude.ai API 兼容网关、账号池与网页镜像服务。项目通过统一管理多个 Claude.ai 账号并自动轮询可用账号，将 Claude 模型能力以 OpenAI API 和 
> L44: - **账号轮询**：API 请求自动轮询可用账号，请求失败时可按配置换号重试，避免单个账号异常影响服务。

## 星数曲线

```mermaid
xychart-beta
    title "basketikun/claude2api 星数(近 8 点)"
    x-axis ["2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 217 --> 228
    line [218, 221, 222, 223, 224, 225, 227, 227]
```

2026-12-20 218 → 2027-01-02 227（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ea82be791076` · [字段定义](../../DATASET.md)*
