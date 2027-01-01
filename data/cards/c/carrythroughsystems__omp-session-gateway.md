# carrythroughsystems/omp-session-gateway

⭐ 59 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/carrythroughsystems/omp-session-gateway) · [官网](https://carrythroughsystems.github.io/omp-session-gateway/) · 组织维护

**在手机浏览器集中查看并响应终端里的 OMP 编码代理会话**

面向使用 Oh My Pi（OMP）编码代理的开发者的会话网关：自动发现主机上启用协作的 omp 进程，在私有网页目录中列出活跃会话；会话等待输入时切到 Needs you 状态并按最旧请求排序，点击即可打开 OMP 自带的加密 View（只读）或 Control（交互）客户端，支持照片附加、后台提醒、最多八个主机，以及经管理员批准后在 Tern 中新建会话。守护进程仅绑定回环地址，访问经 Tailscale tailnet HTTPS 与登录白名单，不存储转录、链接或遥测。要求 Bun 1.4.5+、OMP 18.1.20+ 与 Tailscale TUN 模式。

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

- 自动发现协作会话，10 秒轮询无需二维码或复制链接
- Needs you 状态按最旧等待请求优先排序
- 通过 OMP 自带加密 View/Control 客户端打开具体请求
- 回环守护进程 + Tailscale 白名单 + 元数据-only 目录

## 适用场景

- 在手机上响应终端编码代理的提问与审批
- 同时管理多个主机上的 OMP 会话
- 远程阅读正在运行的代理会话进展

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Keep using Oh My Pi in your terminal. OMP Session Gateway lists your collaboration-enabled sessions, shows which nee
> L27: 1. **Discover automatically.** Every collaboration-enabled `omp` process on the host appears in **OMP Sessions**, t
> L17: Works with stock OMP 18.1.20+ — no fork or custom build.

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `6ff922897575` · [字段定义](../../DATASET.md)*
