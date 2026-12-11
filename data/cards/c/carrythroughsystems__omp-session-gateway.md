# carrythroughsystems/omp-session-gateway

⭐ 55 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/carrythroughsystems/omp-session-gateway) · [官网](https://carrythroughsystems.github.io/omp-session-gateway/) · 组织维护

**在手机浏览器中统一查看与响应终端 OMP 编码代理会话的网关**

面向在终端使用 Oh My Pi（OMP）编码代理的开发者：网关在主机上自动发现启用了协作的 omp 进程，按 10 秒轮询生成私有会话目录；当会话等待输入时切换到 Needs you 视图并优先展示最旧请求，点击即打开 OMP 自带的加密 View（只读）或 Control（可回复）客户端。安全机制包括仅绑定回环地址的守护进程、Tailscale tailnet HTTPS 访问、链接按次获取不存储、仅传元数据不存转录。要求 Bun 1.4.5+、OMP 18.1.20+ 与主机及手机上的 Tailscale TUN 模式，仅支持单用户工作站部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每 10 秒自动发现主机上的协作会话，无需逐会话扫码或复制链接
- Needs you 视图按最旧优先整理等待输入的会话
- 通过 OMP 原生加密 View/Control 客户端打开会话，链接按次获取且不存储
- 仅回环守护进程 + Tailscale Serve + 精确登录白名单的私有设计

## 适用场景

- 在手机上查看哪些终端代理会话正在等待我的输入
- 外出时通过 Control 客户端远程回复代理请求或附加照片
- 一台设备管理最多八台主机上的 OMP 会话与后台提醒

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Keep using Oh My Pi in your terminal. OMP Session Gateway lists your collaboration-enabled sessions, shows which nee
> L27: 1. **Discover automatically.** Every collaboration-enabled `omp` process on the host appears in **OMP Sessions**, t
> L110: - **Loopback-only daemon** — `omp-gatewayd` binds to `127.0.0.1` and optionally `::1`, never to a network interfac

## 星数曲线

```mermaid
xychart-beta
    title "carrythroughsystems/omp-session-gateway 星数(近 6 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-21", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 49 --> 56
    line [50, 51, 52, 54, 55, 55]
```

2026-11-12 50 → 2026-12-11 55（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `eb47ec5202ea` · [字段定义](../../DATASET.md)*
