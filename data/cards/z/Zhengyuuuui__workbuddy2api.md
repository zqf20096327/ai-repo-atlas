# Zhengyuuuui/workbuddy2api

⭐ 36 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/Zhengyuuuui/workbuddy2api) · 个人维护 · 中文 README

**将 CodeBuddy/WorkBuddy 接口转为 OpenAI/Anthropic/Responses 协议的本地网关**

本地运行的 API 代理服务，把腾讯 CodeBuddy（国内版）与 WorkBuddy AI（海外版）的底层接口转换为 OpenAI Chat Completions、Anthropic Messages 与 Responses 三种协议格式，供 Codex CLI、Claude Code 及其他 OpenAI 兼容客户端接入。内置官方客户端请求头指纹模拟、429 熔断与限速防护、多账号隔离、消息压缩与脱敏模块。通过 uv 运行 Python 服务，浏览器登录后 token 存本地 session 文件；模型列表随上游变动，免费账号部分模型不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI / Anthropic / Responses 三协议转换，兼容 Codex CLI、Claude Code、CC Switch 等客户端
- 双平台独立路由，启动参数一键切换，同一套认证与代理逻辑
- 官方客户端指纹模拟（UA、会话 ID 链、previous_response_id 等）与限速/熔断机制
- 国内 37 个、海外 26 个实测模型列表及上下文档位报告（GET /v1/models）

## 适用场景

- 把 CodeBuddy/WorkBuddy 账号接入 Codex CLI 或 Claude Code 等编码客户端
- 在本地以 OpenAI 兼容接口统一调用多平台模型
- 多账号场景下隔离并切换工作/个人登录态

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L18: 一个轻量级的本地 API 代理服务，将腾讯 **CodeBuddy（国内版）** 与 **WorkBuddy AI（海外版）** 的底层接口转换为标准的 OpenAI、Anthropic 和 Responses 协议格式。
> L57: - **协议转换** - 支持 OpenAI Chat Completions、Anthropic Messages API 和 Responses 三种标准格式，兼容 Codex / Claude Code / DSH 等主流客
> L66: ## 安装

## 星数曲线

```mermaid
xychart-beta
    title "Zhengyuuuui/workbuddy2api 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-16", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 29 --> 37
    line [30, 31, 32, 33, 35, 36, 36]
```

2026-12-02 30 → 2027-01-01 36（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d6ed4f40a5e3` · [字段定义](../../DATASET.md)*
