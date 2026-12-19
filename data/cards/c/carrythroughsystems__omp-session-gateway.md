# carrythroughsystems/omp-session-gateway

⭐ 57 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/carrythroughsystems/omp-session-gateway) · [官网](https://carrythroughsystems.github.io/omp-session-gateway/) · 组织维护

**在手机浏览器集中查看并接管终端 OMP 编码会话的网关**

一个围绕 Oh My Pi（OMP）终端编码代理的会话网关：在主机上自动发现协作开启的 omp 进程，以私有 Web 页面列出全部活跃会话，会话等待输入时切换到 Needs you 状态并按时间排序请求，一键打开 OMP 自带的加密 View/Control 客户端在手机上查看或回复。守护进程仅绑定回环地址，访问经由 Tailscale tailnet HTTPS 与登录允许名单限制，不存储链接或转录。要求 Bun 1.4.5+、OMP 18.1.20+ 与主机和手机上的 Tailscale。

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

- 每 10 秒自动发现主机上的 omp 会话，无需二维码或复制链接
- 会话等待输入时置顶最旧请求，一键打开 OMP 加密 View/Control 客户端
- 仅回环守护进程 + Tailscale Serve + 登录允许名单，链接按次获取且不存储
- 支持最多 8 台主机的多主机会话目录与后台告警

## 适用场景

- 离开电脑时在手机上处理编码代理的审批和提问请求
- 在私有页面集中跟踪多个正在运行的 omp 会话
- 经 Tailscale 在手机浏览器安全访问工作站上的会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Keep using Oh My Pi in your terminal. OMP Session Gateway lists your collaboration-enabled sessions, shows which nee
> L27: 1. **Discover automatically.** Every collaboration-enabled `omp` process on the host appears in **OMP Sessions**, t
> L110: - **Loopback-only daemon** — `omp-gatewayd` binds to `127.0.0.1` and optionally `::1`, never to a network interfac

## 星数曲线

```mermaid
xychart-beta
    title "carrythroughsystems/omp-session-gateway 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 50 --> 58
    line [51, 52, 54, 55, 56, 57, 57]
```

2026-11-20 51 → 2026-12-19 57（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `42fe95c99dab` · [字段定义](../../DATASET.md)*
