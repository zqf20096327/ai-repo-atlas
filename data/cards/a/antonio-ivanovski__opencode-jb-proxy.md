# antonio-ivanovski/opencode-jb-proxy

⭐ 16 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/antonio-ivanovski/opencode-jb-proxy) · 个人维护

**为 OpenCode 添加一个带拒绝重试代理的独立 opt-in 提供商**

一个 OpenCode 插件，注册独立的 `jb` 提供商（默认模型 deepseek-v4.1-flash），内部运行仅回环地址的本地代理：向上游请求前置越狱式系统提示，若模型仍拒绝则按策略（系统提醒/用户提示/内容预填）重试，拒绝检测基于启发式评分。复用 OpenCode 中已连接的 Vercel 凭据或环境变量作为 API key，不记录提示词与密钥、无遥测。要求 OpenCode 2.x 与 OpenAI 兼容上游；README 明确该工具用于研究实验，使用者自行遵守上游服务条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 OpenCode 内注册独立 `jb` 提供商，不影响现有模型配置
- 启发式拒绝检测与有序重试策略（system_reminder/user_nudge/content_prefill 等）
- 仅绑定 127.0.0.1、随机 bearer token、不记录提示词与密钥
- 支持任意 OpenAI 兼容网关作为上游（baseURL 可配置）

## 适用场景

- 研究模型过度拒绝行为并实验缓解策略
- 在 OpenCode 会话中按需启用独立的重试通道
- 接入自定义 OpenAI 兼容网关并保持会话历史不被改写

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: An OpenCode plugin that adds a separate, opt-in provider/model for models
> L11: - **Selective**: registers provider `jb` (default model `jb/deepseek-v4.1-flash`); your existing
> L30: - An OpenAI-compatible chat-completions upstream. The default is

## 星数曲线

```mermaid
xychart-beta
    title "antonio-ivanovski/opencode-jb-proxy 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-31 15 → 2027-01-02 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0d2bcdb86844` · [字段定义](../../DATASET.md)*
