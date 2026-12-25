# dtzp555-max/ocp

⭐ 152 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/dtzp555-max/ocp) · 个人维护

**将 Claude Pro/Max 订阅转为 OpenAI 兼容 API 的本地代理**

OCP 是一个 MIT 许可的本地代理（默认端口 3456），把 Claude Pro/Max 订阅通过官方 claude CLI 转换为 OpenAI 兼容的 /v1/chat/completions 接口。机制上按 OPENAI_BASE_URL 协议向 Cline、Aider、Continue.dev 等工具提供服务；支持 LAN 多用户 per-key 认证与配额、可选的响应缓存（singleflight 防击穿）、长推理 SSE 心跳，并以 ALIGNMENT.md + CI 门禁约束与 cli.js 端点对齐。通过 git clone + node setup.mjs 安装，依赖 Node.js 22.13+ 与 Claude CLI；Windows 不支持 TUI 模式与 ocp CLI。项目为单一维护者、pre-1.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将订阅流量经官方 claude CLI 转为 OpenAI 兼容端点，无需单独 API key
- LAN 多设备 per-key 认证、独立用量追踪与每日/每周/每月配额
- 可选 SHA-256 响应缓存（按 key 隔离 + singleflight），默认关闭
- ALIGNMENT.md 强制每个转发端点引用 cli.js 行号，CI 拦截漂移 PR

## 适用场景

- 让多台设备/多个 IDE 复用一份 Claude Pro/Max 订阅
- 为家庭成员设备分别设置请求配额
- 给只支持 OpenAI 协议的工具接入 Claude 订阅

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: OCP turns your Claude Pro/Max subscription into a standard OpenAI-compatible API on localhost. Any tool that speaks
> L34: - **`cli.js` alignment + CI guardrail.** LLM-assisted code drifts easily — it's tempting to invent plausible-lookin
> L163: OCP translates OpenAI-compatible `/v1/chat/completions` requests into `claude --output-format stream-json` CLI cal

## 星数曲线

```mermaid
xychart-beta
    title "dtzp555-max/ocp 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25"]
    y-axis "stars" 144 --> 153
    line [145, 146, 148, 149, 150, 151, 152, 152]
```

2026-11-26 145 → 2026-12-25 152（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `718c1727bf39` · [字段定义](../../DATASET.md)*
