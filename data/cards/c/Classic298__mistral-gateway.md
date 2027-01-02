# Classic298/mistral-gateway

⭐ 34 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/Classic298/mistral-gateway) · 个人维护

**本地 OpenAI 兼容网关，让订阅客户端使用 Mistral Vibe 模型**

单文件 Python 代理（仅标准库依赖），将 OpenAI 兼容的聊天客户端请求转发到 Mistral 公共 API，并复用官方 Vibe CLI 登录生成的密钥，使请求计入 Vibe 订阅额度。修正 Mistral 与 OpenAI 响应差异，处理 reasoning_effort 级别映射、限流重试与 Studio key 降级备选，提供 /v1/chat/completions、/v1/responses、/v1/models、/usage、/quota 等端点。要求 Python 3.10+ 与含 coding 额度的 Mistral Vibe 计划。README 声明为非官方项目，并含条款解读章节。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容端点转发至 Mistral API，复用 Vibe CLI 密钥
- reasoning_effort 级别自动映射到模型支持的最近级别
- 限流重试与可选 Studio API key 降级备选
- 按日记录 token 用量并展示订阅额度使用情况

## 适用场景

- 让 Open WebUI 等客户端接入 Mistral Vibe 订阅内的模型
- 编辑器与脚本通过 OpenAI 兼容接口调用 Vibe 额度
- 跟踪 Vibe 密钥的用量与配额消耗

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A small local proxy that lets any OpenAI-compatible chat client (Open WebUI, editors, scripts) use the models includ
> L200: - Serves `/v1/chat/completions`, `/v1/responses` and `/v1/models` on `127.0.0.1:8788` and passes them to Mistral's

## 星数曲线

```mermaid
xychart-beta
    title "Classic298/mistral-gateway 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 19 --> 35
    line [20, 21, 22, 24, 25, 26, 27, 29, 31, 33, 34, 34]
```

2026-12-03 20 → 2027-01-02 34（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `09a196fdd04a` · [字段定义](../../DATASET.md)*
