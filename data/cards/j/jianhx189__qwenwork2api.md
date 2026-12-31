# jianhx189/qwenwork2api

⭐ 14 · HTML · MIT · 推送 2026-11-20 · [GitHub](https://github.com/jianhx189/qwenwork2api) · 个人维护 · 中文 README

**把千问办公积分转为 OpenAI 兼容 API 的自托管网关**

Node.js 编写的反向代理网关：将千问办公（QwenWork）账号的办公积分转换为 OpenAI 兼容的 /v1/chat/completions 接口，支持 lite 到 enterprise 六个档位及 deepseek/glm 映射，零第三方依赖、无 Docker、无数据库（本地 JSON 存储）。内置密码登录的 Web 控制台（看板/用量/日志/账号/密钥/设置六个页面），提供多账号轮转、按账号×模型粒度的 429 冷却、token 自动续期与响应模型名改写。运行需 Node ≥ 18.17，并需从官方客户端 deb 包提取签名 wasm 组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI 兼容 /v1/chat/completions 接口，Claude Code、Codex、Chatbox、OpenWebUI 等可直接接入
- 多账号号池轮转：按剩余积分挑号、401 自动续期、5xx 换号重试
- 自带密码登录控制台：数据看板、用量分析、调用日志、账号与密钥管理、模型可用性自检
- 零第三方依赖，node server.mjs 直接运行，账号与用量存本地 JSON

## 适用场景

- 在 Claude Code/Codex 等客户端里用千问办公积分调用模型
- 自托管管理多个 QwenWork 账号的积分与调用日志
- 给团队提供一个统一的 OpenAI 兼容 Base URL

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: 把**千问办公**（QwenWork）的办公积分变成标准的 **OpenAI 兼容 API**，自带实时控制台。
> L11: - **一个 Base URL 打通全部档位**：`/v1/chat/completions` 直接用，Claude Code、Codex、Chatbox、DSH、OpenWebUI 都能接。
> L91: server.mjs               HTTP / 账号池 / 重试 / 管理 API

## 星数曲线

```mermaid
xychart-beta
    title "jianhx189/qwenwork2api 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 7 --> 15
    line [8, 9, 10, 11, 12, 13, 14, 14]
```

2026-12-02 8 → 2026-12-31 14（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e4efed8e3ddf` · [字段定义](../../DATASET.md)*
