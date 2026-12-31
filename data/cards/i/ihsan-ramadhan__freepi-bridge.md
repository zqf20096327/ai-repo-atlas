# ihsan-ramadhan/freepi-bridge

⭐ 47 · Rust · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/ihsan-ramadhan/freepi-bridge) · 个人维护

**把 FreePi 账户封装为 OpenAI 兼容 HTTP API 的本地代理**

用 Rust 编写的单个二进制桥接程序：FreePi 官方 API 只接受其自有客户端且需先产生广告曝光，该桥接处理这两点后把请求转发到 api.freepi.ai，对外提供 /v1/chat/completions（含 SSE 流式）与 /v1/models 端点，使 OpenAI 兼容应用可直接使用 FreePi 账户额度。内置会话槽排队（429/Retry-After）、自动广告上报（默认每 10 分钟，可关闭）、doctor 自检、用量查询、开机自启单元与 SHA-256 校验的自更新。限制：账户同时仅一个补全请求，免费路径仅文本输入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容端点：/v1/models、/v1/chat/completions（SSE 流式）、/health
- 单静态 Rust 二进制，无需运行时与额外服务
- 自动广告上报（FREEPI_AUTO_AD）与并发会话槽排队机制
- doctor 自检、usage 用量统计、systemd/LaunchAgent/计划任务自启

## 适用场景

- 让 opencode 等本地工具走 FreePi 免费额度
- 在无浏览器/Node 的服务器或 CI 上以 FREEPI_TOKEN 运行
- 多客户端共享一个 FreePi 账户时排队避免 429

## 场景标签

 · 领域:LLM 基础设施/API 代理

## 证据(README 行号)

> L3: **An OpenAI-compatible HTTP API for a FreePi account.**
> L14: completions work. The bridge handles both and forwards requests to
> L15: `api.freepi.ai`, so any OpenAI-compatible app (opencode, pi, omp, 9router, etc) can use your FreePi account.

## 星数曲线

```mermaid
xychart-beta
    title "ihsan-ramadhan/freepi-bridge 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-20", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 27 --> 48
    line [28, 29, 31, 33, 39, 41, 44, 45, 47, 47]
```

2026-12-02 28 → 2026-12-31 47（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `4c22a710ff17` · [字段定义](../../DATASET.md)*
