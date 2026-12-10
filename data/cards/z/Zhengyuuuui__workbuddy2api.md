# Zhengyuuuui/workbuddy2api

⭐ 32 · Python · NOASSERTION · 推送 2026-11-26 · [GitHub](https://github.com/Zhengyuuuui/workbuddy2api) · 个人维护 · 中文 README

**面向开发者的 CodeBuddy/WorkBuddy 反代网关，转 OpenAI/Anthropic 协议**

本地 API 代理服务，将腾讯 CodeBuddy（国内版）与 WorkBuddy AI（海外版）的底层接口转换为 OpenAI Chat Completions、Anthropic Messages 和 Responses 三种协议格式。通过启动参数在两平台间切换，复用同一套认证与代理逻辑。内置官方客户端请求头指纹模拟、429 熔断、限速器、消息压缩与脱敏模块，支持 function calling 与 SSE 流式输出。使用 uv 运行 Python 服务，浏览器登录后 token 存本地 session 文件。README 注明模型列表随平台更新变化，以实际接口返回为准。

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

- 双平台（国内 copilot.tencent.com / 海外 workbuddy.ai）同一套代码一键切换
- 三种协议转换：OpenAI Chat Completions / Anthropic Messages / Responses
- 官方客户端指纹模拟与会话级 ID 链延续，含回归测试锁定
- 熔断状态查看、额度查询与 429 全局限速（1 QPS）

## 适用场景

- 在 Codex CLI 或 Claude Code 中接入 CodeBuddy/WorkBuddy 的模型池
- 用标准 OpenAI 兼容客户端调用国内平台上的国产模型
- 工作/个人多账号登录态隔离与切换

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L18: 一个轻量级的本地 API 代理服务，将腾讯 **CodeBuddy（国内版）** 与 **WorkBuddy AI（海外版）** 的底层接口转换为标准的 OpenAI、Anthropic 和 Responses 协议格式。
> L57: - **协议转换** - 支持 OpenAI Chat Completions、Anthropic Messages API 和 Responses 三种标准格式，兼容 Codex / Claude Code / DSH 等主流客

## 星数曲线

```mermaid
xychart-beta
    title "Zhengyuuuui/workbuddy2api 星数(近 8 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-25", "2026-12-04", "2026-12-05", "2026-12-10"]
    y-axis "stars" 25 --> 33
    line [26, 27, 28, 29, 30, 31, 32, 32]
```

2026-11-11 26 → 2026-12-10 32（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1e19b79de97a` · [字段定义](../../DATASET.md)*
