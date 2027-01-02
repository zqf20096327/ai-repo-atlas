# christiandoxa/prodex

⭐ 63 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/christiandoxa/prodex) · [官网](https://github.com/christiandoxa/prodex/releases) · 个人维护

**多账号多供应商的 Codex CLI 包装器，带配额轮换与网关**

Prodex 以 CLI 包装器形式管理多个 Codex 账号：当配额耗尽时在合规 profile 间自动轮换，并保持会话与创建它的 profile 绑定。支持 profile 路由与会话级 provider 桥两条路径，可在同一前端下启动 Gemini、Claude、Copilot、DeepSeek 等供应商；内置 OpenAI 兼容网关、配额预检与配额视图，代理仅在请求提交前轮换且不重放已提交输出。安装时需自备官方 Codex CLI（0.153.2+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Codex 账号配额感知路由与自动轮换，仅提交前轮换、不中断流
- 同一前端启动多种供应商：Gemini/Claude/Copilot/Kiro/DeepSeek 等
- OpenAI 兼容 provider 网关，支持 Responses/Chat Completions/Messages/embeddings 路由
- profile 凭据隔离，各供应商提供 prodex quota 配额视图

## 适用场景

- 同时持有多个 Codex 账号，配额用尽自动切换
- 在不更换前端的情况下让 Codex 走非 OpenAI 供应商
- 集中查看各账号/供应商的配额与用量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: `prodex` is a multi-account, multi-provider Codex wrapper with quota-aware profile routing.
> L43: - **Profile-backed routing**: persisted profiles that Prodex can select, rotate, and inspect where provider APIs al
> L61: `prodex gateway` starts the OpenAI-compatible provider bridge in the foreground. The listener defaults to loopback

## 星数曲线

```mermaid
xychart-beta
    title "christiandoxa/prodex 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-14", "2027-01-02"]
    y-axis "stars" 62 --> 65
    line [63, 64, 64]
```

2026-12-04 63 → 2027-01-02 64（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `4f724eb21634` · [字段定义](../../DATASET.md)*
