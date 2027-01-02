# Vurzumm/Aegis

⭐ 5 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Vurzumm/Aegis) · [官网](https://orclabs.io) · 个人维护

**网站与 HTTP API 的自主 AI 安全防护中间件**

以单个 Go 二进制运行于 Nginx 与应用之间的中间件，执行访问规则、限制自动化探测、对繁忙端点设置工作量上限，并监控服务器与数据库活动；也可仅监控现有日志而不改变流量路径。本地规则独立生效，AI 审查为可选功能（OpenAI/Claude/DeepSeek 三选一，密钥在服务器端加密）。提供私密仪表盘、沙盒模式（预演拦截而不实际阻断）、SSH 隧道访问与事件时间线。需 systemd、sudo、Bash 与既有 Nginx HTTPS 站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Go 二进制部署于 Nginx 与应用之间，无需安装 Go 即可安装
- 针对 AI 渗透测试工具（ARTEX/ARTEX-Ultra/Decepticon 等）的路由级防护
- 沙盒模式预演拦截效果并导出 JSON 统计
- 本地规则独立生效，AI 审查可随时断开

## 适用场景

- 为已有 Nginx HTTPS 站点增加自动限速与探测防护
- 在沙盒中预览拦截规则效果后再切换为强制执行
- 集中查看 Web/SSH/数据库/登录事件与事故时间线
- 对公开与混合路由配置网关凭据与路由策略

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L15: **Aegis protects websites and APIs and monitors server and database activity.** Run one Go binary between Nginx and
> L149: Aegis can block a request that identifies itself as ARTEX, slow a browser probing restricted pages and refuse an u

## 星数曲线

```mermaid
xychart-beta
    title "Vurzumm/Aegis 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2a82523f03ef` · [字段定义](../../DATASET.md)*
