# ihsan-ramadhan/freepi-bridge

⭐ 41 · Rust · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/ihsan-ramadhan/freepi-bridge) · 个人维护

**把 FreePi 账户封装成 OpenAI 兼容 HTTP API 的自托管网关**

用 Rust 编写的单二进制桥接服务：FreePi 上游 API 只接受其官方客户端且要求先产生广告曝光，本桥接程序处理这两点后将请求转发到 api.freepi.ai，使 OpenAI 兼容的客户端可通过 http://127.0.0.1:8787/v1 调用 FreePi 账户额度。内置守护进程管理（start/stop/status）、自动广告上报（默认每 10 分钟，可关闭）、并发槽位排队、自更新、systemd/LaunchAgent/计划任务自启动与 doctor 自检。使用消耗用户自己的 FreePi 账户配额；自动上报广告的说明中提示可能触发账户审查。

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

- 单静态 Rust 二进制，无需运行时或额外服务
- 提供 /v1/models 与 /v1/chat/completions（含 SSE 流式）端点
- 默认自动上报广告曝光（FREEPI_AUTO_AD，可关闭并改用手动页面）
- 支持排队等待上游单并发槽位、doctor 自检与 systemd/LaunchAgent/计划任务自启动

## 适用场景

- 让 OpenAI 兼容的 CLI/编辑器工具接入 FreePi 账户额度
- 在无 Node 和浏览器的服务器/容器上以 FREEPI_TOKEN 运行免费补全
- 通过 /health 与 usage 命令监控账户额度与桥接状态

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: FreePi's API only accepts its own client and needs an ad impression before free
> L14: completions work. The bridge handles both and forwards requests to
> L15: `api.freepi.ai`, so any OpenAI-compatible app (opencode, pi, omp, 9router, etc) can use your FreePi account.

## 星数曲线

```mermaid
xychart-beta
    title "ihsan-ramadhan/freepi-bridge 星数(近 12 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16"]
    y-axis "stars" 19 --> 43
    line [21, 22, 24, 25, 26, 28, 29, 31, 33, 39, 41, 41]
```

2026-11-17 21 → 2026-12-16 41（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `46ae734953f5` · [字段定义](../../DATASET.md)*
