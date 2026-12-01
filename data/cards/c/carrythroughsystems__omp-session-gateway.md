# carrythroughsystems/omp-session-gateway

⭐ 52 · TypeScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/carrythroughsystems/omp-session-gateway) · [官网](https://carrythroughsystems.github.io/omp-session-gateway/) · 组织维护

**从手机浏览器列出并操控终端 OMP 编码代理会话的私有网关**

面向在终端使用 Oh My Pi（OMP）编码代理的开发者：网关自动发现主机上启用协作的 omp 会话进程（10 秒轮询），在私有 Web 目录中列出会话，将等待输入的最旧请求置顶提示，点击后打开 OMP 自带的加密 View/Control 客户端。依赖 Bun 1.4.5+、OMP 18.1.20+ 与 Tailscale TUN 模式的 tailnet HTTPS 访问，仅限单用户工作站，经发布压缩包安装并提供 doctor 自检。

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

- 自动发现主机上的协作会话，无需逐会话扫码或复制链接
- Needs you 视图将最旧等待请求置顶，一键打开加密 View/Control 客户端
- 仅绑定 loopback，经 Tailscale Serve 与登录白名单提供访问，不存储链接或转录
- 支持多主机（最多 8 台）会话列表与后台提醒，可从 Tern 发起新会话

## 适用场景

- 离开工位时在手机上查看并回应 OMP 会话的输入请求
- 同时跟踪多台主机上的多个编码代理会话
- 在私有网络内远程审阅会话进度（只读 View）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Keep using Oh My Pi in your terminal. OMP Session Gateway lists your collaboration-enabled sessions, shows which nee
> L27: 1. **Discover automatically.** Every collaboration-enabled `omp` process on the host appears in **OMP Sessions**, t
> L98: - **New sessions** — Where an administrator has enabled it, start a new `omp` session in Tern from approved project

## 星数曲线

```mermaid
xychart-beta
    title "carrythroughsystems/omp-session-gateway 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-21", "2026-12-01"]
    y-axis "stars" 43 --> 53
    line [47, 44, 50, 51, 52, 52]
```

2026-10-29 47 → 2026-12-01 52（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d86bd0e7cf3c` · [字段定义](../../DATASET.md)*
