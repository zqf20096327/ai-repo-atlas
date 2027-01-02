# Zhengyuuuui/workbuddy2api

⭐ 37 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/Zhengyuuuui/workbuddy2api) · 个人维护 · 中文 README

**本地反代网关：将 CodeBuddy/WorkBuddy 接口转为标准 AI 协议**

以 FastAPI 实现的本地 API 代理服务，将腾讯 CodeBuddy（国内版）与 WorkBuddy AI（海外版）的底层接口转换为 OpenAI Chat Completions、Anthropic Messages 与 Responses 三种标准协议格式。通过启动参数在双平台间切换，共享同一套认证与代理逻辑。内置官方客户端请求头指纹模拟、多账号 session 隔离、429 熔断状态接口、消息压缩与敏感信息脱敏模块，并附 probe_models.py 脚本逐个实测上游模型可用性。默认监听 127.0.0.1，通过 uv 运行。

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
- 双平台（国内 CodeBuddy / 海外 WorkBuddy）一键切换，同一套代码与认证逻辑
- 官方客户端指纹模拟：请求头对齐、conversation_id 链式传递、大请求体 gzip
- 多账号 session 隔离、熔断状态查询接口（/v1/breaker）与额度查询（/v1/credits）

## 适用场景

- 让标准 OpenAI 兼容客户端接入 CodeBuddy / WorkBuddy 的模型池
- 在 Codex CLI 或 Claude Code 中使用国产模型（GLM / DeepSeek / Kimi 等）
- 国内跑不到的海外模型通过海外端口接入
- 多账号切换管理个人与工作登录态

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L18: 一个轻量级的本地 API 代理服务，将腾讯 **CodeBuddy（国内版）** 与 **WorkBuddy AI（海外版）** 的底层接口转换为标准的 OpenAI、Anthropic 和 Responses 协议格式。
> L57: - **协议转换** - 支持 OpenAI Chat Completions、Anthropic Messages API 和 Responses 三种标准格式，兼容 Codex / Claude Code / DSH 等主流客

## 星数曲线

```mermaid
xychart-beta
    title "Zhengyuuuui/workbuddy2api 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-16", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 29 --> 37
    line [30, 31, 32, 33, 35, 36, 36]
```

2026-12-03 30 → 2027-01-02 36（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3136874ebb2e` · [字段定义](../../DATASET.md)*
