# yequ172672/dsh-codex-subscription

⭐ 32 · JavaScript · 推送 2026-11-08 · [GitHub](https://github.com/yequ172672/dsh-codex-subscription) · 个人维护 · 中文 README

**DSH 插件：复用 Codex CLI 订阅凭证调用 ChatGPT 订阅模型**

DeepSeek Harness（DSH）的 LLM 适配器插件：读取 Codex CLI 登录后写入 ~/.codex/auth.json 的 OAuth 令牌，在 DSH 中接入 ChatGPT 订阅后端的 Responses API，免去 API Key。机制包括凭证热跟随（每请求重读文件）、refresh_token 自动刷新与可选原子写回、模型目录实时拉取及多级回退、SSE 流式映射为 DSH 的 reasoning/text/tool-call 块。通过官方 dsh plugin 命令安装后自动激活。限制：仅支持文件存储凭证，文本 only（拒绝图片），需可访问 chatgpt.com。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 Codex CLI 本地登录凭证，无需 API Key
- 凭证热跟随与 refresh_token 自动刷新、原子写回
- 模型目录实时拉取 + 缓存 + 内置静态列表三级回退
- Responses API SSE 流映射为 reasoning/text/tool-call 块

## 适用场景

- 在 DSH 中用 ChatGPT 订阅模型对话而不另购 API 额度
- Codex CLI 换号/登出后 DSH 侧凭证自动同步
- 国内网络下经代理接入 ChatGPT 订阅后端

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: DSH(DeepSeek Harness)LLM 适配器插件:**直接复用 Codex CLI 的本地登录凭证**,在 DSH 中
> L11: 这是一个标准的 **dsh 插件包**:包内 `dsh.bundle.patch` 声明使其成为 profile 层,
> L74:   adapter.js    CodexAdapter:fetch + SSE → StreamChunk(含 60s 模型目录缓存)

## 星数曲线

```mermaid
xychart-beta
    title "yequ172672/dsh-codex-subscription 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-19", "2026-12-20", "2026-12-26"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-11-27 30 → 2026-12-26 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bd00941f53ef` · [字段定义](../../DATASET.md)*
