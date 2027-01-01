# carrythroughsystems/omp-session-gateway

⭐ 59 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/carrythroughsystems/omp-session-gateway) · [官网](https://carrythroughsystems.github.io/omp-session-gateway/) · 组织维护

**在手机浏览器中查看和响应终端 OMP agent 会话的网关**

面向在终端使用 Oh My Pi（omp）编码 agent 的用户：网关在主机上以 Bun 后台服务运行，每 10 秒自动发现开启协作的 omp 会话，生成仅元数据的会话目录；当会话等待输入时切换到 Needs you 状态并优先展示最旧请求，点击后打开 OMP 自带的加密 View/Control 客户端完成只读查看或回复。链路仅经 Tailscale tailnet HTTPS（TUN 模式必需，禁用 Funnel），守护进程只绑定 loopback，链接按次获取不存储。要求 omp 18.1.20+ 与 Bun 1.4.5+，提供 doctor 检查命令。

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

- 自动发现主机上的协作 omp 会话，无需二维码或逐会话复制链接
- Needs you 状态按最旧请求优先排列，一键打开 OMP 加密 View/Control 客户端
- loopback-only 守护进程 + Tailscale Serve + 登录允许列表，不存链接与转录
- 支持最多 8 个主机的多主机列表与跨主机告警

## 适用场景

- 离开工位时用手机处理编码 agent 的批准和提问
- 在一个页面统一查看多台主机上的活动 omp 会话
- 按需开启推送提醒，会话等待输入时收到通知

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Keep using Oh My Pi in your terminal. OMP Session Gateway lists your collaboration-enabled sessions, shows which nee
> L27: 1. **Discover automatically.** Every collaboration-enabled `omp` process on the host appears in **OMP Sessions**, t
> L49: - Tailscale on the host and on your phone: a TUN-mode client on the host, and Serve over tailnet HTTPS, **never Fun

## 星数曲线

```mermaid
xychart-beta
    title "carrythroughsystems/omp-session-gateway 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 51 --> 60
    line [52, 54, 55, 56, 57, 58, 59, 59]
```

2026-12-02 52 → 2027-01-01 59（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `984168d1ecc5` · [字段定义](../../DATASET.md)*
