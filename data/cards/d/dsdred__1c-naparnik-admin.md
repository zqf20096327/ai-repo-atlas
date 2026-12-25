# dsdred/1c-naparnik-admin

⭐ 21 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/dsdred/1c-naparnik-admin) · 个人维护

**为 1С:Напарник API 提供多协议网关与团队管理面板**

面向「1С:Напарник разработчика」公共 API 的独立网关与 Web 管理台：接收来自 IDE 与编码代理的请求，转发至 Напарника，并以 OpenAI/Responses/Anthropic/Gemini 兼容格式返回。单端口同时提供四种入站协议，支持 SSE 流、tools 双向透传、usage 与自动上下文压缩。管理台覆盖 IDE 令牌签发（AES-GCM 加密、哈希校验）、多用户角色与密钥归属、请求日志（含阶段计时与 CSV 导出）、配额监控与阈值告警（Telegram/Mattermost/Яндекс/webhook）。Go 编译为单一二进制，SQLite 内置，管理界面经 go:embed 打包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单端口提供 OpenAI Chat/Responses、Anthropic Messages、Gemini 四种协议
- IDE 专用令牌签发与多用户角色管理，密钥 AES-GCM 加密
- 请求日志含阶段计时、上下文填充度与 CSV 导出，支持自动清理
- 配额监控与阈值告警（Telegram/Mattermost/Яндекс Мессенджер/webhook）

## 适用场景

- 组织内多开发者共享 Напарник API，按密钥分配与追踪用量
- 把 Cline、Codex CLI、Claude Code 等工具接入 1С 的 AI 服务
- 监控各密钥剩余配额并在接近阈值时收到告警

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Независимый шлюз и админка для публичного API **«1С:Напарник разработчика»**. Приложение принимает запросы от IDE и 
> L41: |OpenAI Chat Completions|`POST /v1/chat/completions`, `GET /v1/models`|Cline, Kilo Code, Continue, Zed, JetBrains A

## 星数曲线

```mermaid
xychart-beta
    title "dsdred/1c-naparnik-admin 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 8 --> 22
    line [9, 13, 14, 15, 17, 18, 19, 20, 21, 21]
```

2026-11-27 9 → 2026-12-25 21（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7b2e78880623` · [字段定义](../../DATASET.md)*
