# ai-dashboad/ai-panel

⭐ 69 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ai-dashboad/ai-panel) · [官网](https://ai.dtok.io) · 个人维护 · 中文 README

**给需要转售/分发 AI API 的团队提供自托管计费网关**

用 Go（Kratos）+ React 构建的自托管 AI API 网关，对外提供统一的 OpenAI 与 Anthropic 兼容端点（含 SSE 流式、工具调用与跨协议转换），支持 Claude Code、Cursor、Codex 及 SDK 一键配置。上游接入自带 key 的池化管理：优先级分层、加权选择、按 key 的 RPM/日配额、健康探测、冷却与熔断，429/5xx 在首个字节前自动切换到下一个可用 key（含流式请求）。每个客户获得独立 sk-… key、预付费余额与 RPM/TPM/并发限额，内置 SKU、订单、充值与用量计费。以单 Docker 镜像发行，支持 Docker Compose、一键 VPS 安装、离线包与 Coolify；默认 SQLite，可选 PostgreSQL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 双协议端点，支持跨协议转换与 SSE 流式
- 上游 key 池：分层优先级、冷却/熔断、429/5xx 首字节前故障转移
- 按客户的 key、预付费余额、RPM/TPM/并发限额与自定义计价规则
- 单 Docker 镜像安装，支持一键 VPS 部署与离线/内网包

## 适用场景

- 把自有上游 key 打包成计费 API 分发给多个客户
- 为 Claude Code / Cursor 等工具统一配置接入端点
- 多 key 池化下做限流、熔断与故障转移管理
- 内网或离线环境自托管部署 AI 网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  A turnkey, open-source self-hosted AI API gateway written in Go (Kratos) with a React + Ant Design console.
> L44: |**One endpoint, two protocols**|OpenAI-compatible (`/v1/chat/completions`, `/v1/responses`, embeddings, images) an
> L152: AI Panel is a **self-hosted AI API gateway with everything you need to manage API access**. Apps, IDEs and SDKs ta

## 星数曲线

```mermaid
xychart-beta
    title "ai-dashboad/ai-panel 星数(近 11 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7 --> 74
    line [12, 29, 54, 59, 60, 61, 63, 65, 66, 69, 69]
```

2026-12-19 12 → 2027-01-02 69（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fe026cd2e8e6` · [字段定义](../../DATASET.md)*
