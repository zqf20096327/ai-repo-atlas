# eduardopessin/litellm-mysubs

⭐ 12 · Python · MIT · 推送 2026-10-09 · [GitHub](https://github.com/eduardopessin/litellm-mysubs) · [官网](https://pypi.org/project/litellm-mysubs/) · 个人维护

**把 Claude Max/Codex/Antigravity 订阅接入 LiteLLM 的插件**

一个 LiteLLM 代理插件包：通过各提供方的 OAuth 流程获取订阅凭证，将 Claude Max、ChatGPT Plus (Codex) 与 Google Antigravity 订阅封装为 OpenAI 兼容的 LiteLLM 模型。`mysubs-setup` 向 LiteLLM config.yaml 追加一行回调配置并保留备份，凭证以 0600 文件或已有 secret manager 存储，后台带 flock 锁刷新轮换 token。支持 /v1/chat/completions、/v1/responses、/v1/messages 三种协议的流式与非流式，UI 为挂载的 FastAPI 子应用。README 提示订阅凭证的这种用法可能违反提供方条款，且与 `store_model_in_db: true` 不兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种订阅协议（Responses/Cloud Code/Messages）转换为 OpenAI 兼容接口，支持流式
- OAuth 回调支持粘贴 URL 的无依赖路径，可在 SSH/无浏览器机器上完成登录
- 凭证多进程刷新使用 flock 锁，401 后重试与手动续期走同一锁
- 仅追加一行配置，写入前备份 config.yaml，无法解析的文件拒绝写入

## 适用场景

- 把已有的 Claude Max/ChatGPT 订阅以 OpenAI 兼容模型形式接入自己的 LiteLLM 代理
- 个人环境让任意 OpenAI 客户端调用订阅内的模型
- 在代理上追踪订阅用量与配额窗口

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: Serve your Claude Max, ChatGPT Plus (Codex) and Google Antigravity subscriptions as ordinary
> L47: This package absorbs those three differences so any OpenAI client sees plain LiteLLM models.
> L154: - **The UI does not depend on a patched bundle.** `/mysubs` is a mounted FastAPI sub-app and

## 星数曲线

```mermaid
xychart-beta
    title "eduardopessin/litellm-mysubs 星数(近 5 点)"
    x-axis ["2026-10-26", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 13
    line [3, 10, 11, 12, 12]
```

2026-10-26 3 → 2026-12-19 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f33945ec4f4a` · [字段定义](../../DATASET.md)*
