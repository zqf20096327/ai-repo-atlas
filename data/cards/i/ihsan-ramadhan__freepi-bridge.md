# ihsan-ramadhan/freepi-bridge

⭐ 41 · Rust · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/ihsan-ramadhan/freepi-bridge) · 个人维护

**为 FreePi 账户提供 OpenAI 兼容 HTTP API 的 Rust 桥接工具**

单个 Rust 静态二进制，无运行时依赖。FreePi 上游 API 只接受自有客户端且要求先产生广告曝光，本工具处理这两件事并把请求转发到 api.freepi.ai，使任何 OpenAI 兼容应用可使用 FreePi 账户额度。提供守护进程管理（start/stop/doctor）、模型列表、用量查询、自动广告上报、请求排队与会话槽管理、自更新与开机自启（systemd/LaunchAgent/计划任务）。通过 install.sh/install.ps1/Docker/cargo 安装，token 需用官方 CLI 登录一次获取。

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

- OpenAI 兼容端点：/v1/models、/v1/chat/completions（SSE 流式）
- 自动广告上报（FREEPI_AUTO_AD）与账户级并发排队（429/Retry-After）
- 自更新校验 SHA-256，支持 systemd/LaunchAgent/Scheduled Task 自启
- 无外部依赖的单二进制分发，覆盖 Linux/macOS/Windows

## 适用场景

- 让 opencode 等兼容 OpenAI API 的工具走 FreePi 账户额度
- 在无浏览器/无 Node.js 的服务器或 CI 中持有并使用 FreePi token
- 自托管一个本地 LLM API 网关并管理账户配额

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An OpenAI-compatible HTTP API for a FreePi account.**
> L15: `api.freepi.ai`, so any OpenAI-compatible app (opencode, pi, omp, 9router, etc) can use your FreePi account.

## 星数曲线

```mermaid
xychart-beta
    title "ihsan-ramadhan/freepi-bridge 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-19"]
    y-axis "stars" 21 --> 42
    line [22, 24, 25, 26, 28, 29, 31, 33, 39, 41, 41]
```

2026-11-20 22 → 2026-12-19 41（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `069d63dfddea` · [字段定义](../../DATASET.md)*
