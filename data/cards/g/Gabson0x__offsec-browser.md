# Gabson0x/offsec-browser

⭐ 51 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Gabson0x/offsec-browser) · 个人维护

**供 AI agent 驱动浏览器做渗透测试的 Chrome MCP 服务器**

面向 Claude、OpenCode、Cursor 等 AI agent 的 Chrome/Chromium MCP 服务器，提供导航、JS 执行、控制台/网络捕获、请求拦截篡改、服务端重放、Cookie/localStorage 控制、XSS 反射探测等约 25 个工具，并支持复用真实浏览器配置文件（副本或 attach 模式，不写入原 profile）。通过 git clone 与 npm install 安装，以 stdio 运行 MCP 服务器；需 Node >= 18 与本地 Chrome/Chromium。README 强调仅用于授权测试，可通过环境变量限制可访问主机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 请求拦截与篡改、服务端重放、Cookie 注入等渗透测试原语以 MCP 工具形式提供
- IDOR/BOLA 双上下文权限测试 harness 与 DOM-XSS 污点扫描（taint_scan）
- auto_recon 一次调用生成指纹、安全头、CORS、敏感信息等结构的证据报告
- 三种启动模式（ephemeral/profile copy/attach）保证原浏览器 profile 不被写入

## 适用场景

- 授权的 bug bounty 中让 agent 自动探测 XSS 与 IDOR
- 对 Web 目标做请求篡改与重放等运行时 PoC 验证
- 复用已登录 Chrome 会话做认证后的安全测试
- 批量生成 HAR/JSON 证据文件与截图报告

## 场景标签

`浏览器自动化` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L3: > A **Chrome/Chromium Model Context Protocol (MCP) server** for offensive-security
> L4: > runtime PoC testing — built for AI agents (Claude, OpenCode, Cursor, etc.) to

## 星数曲线

```mermaid
xychart-beta
    title "Gabson0x/offsec-browser 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 24 --> 53
    line [26, 43, 44, 46, 47, 50, 51, 51]
```

2026-12-21 26 → 2027-01-02 51（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ed3c5a6ade0a` · [字段定义](../../DATASET.md)*
