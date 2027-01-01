# Gabson0x/offsec-browser

⭐ 51 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Gabson0x/offsec-browser) · 个人维护

**面向 AI agent 的渗透测试 Chrome MCP 服务器**

一个 Chrome/Chromium 的 MCP 服务器，为 Claude、OpenCode、Cursor 等 AI agent 提供浏览器操作原语：导航、执行 JS、抓取控制台/网络流量、拦截篡改请求、服务端重放、Cookie/localStorage 控制、XSS 反射探测与 DOM 污点追踪，并支持复用已登录浏览器配置文件（副本/attach 模式，声明不改动原配置）。通过 git clone 后 npm install 以 Node >= 18 运行，stdio 方式接入 MCP 客户端，支持 headless/headed 与 Xvfb。提供 OFFSEC_BROWSER_ALLOWED_HOSTS 限制目标主机。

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

- auto_recon 一次性侦察并输出 markdown 证据报告
- 特权对 IDOR/BOLA 测试流（隔离上下文、会话快照/恢复）
- taint_scan 污点追踪发现 DOM-XSS（source→sink、带调用栈）
- 请求拦截/篡改/延迟/服务端重放原语

## 适用场景

- 给 AI agent 接入真实浏览器做授权渗透测试
- 漏洞赏金项目中批量做 XSS 与越权（IDOR/BOLA）验证
- 在隔离上下文中跨身份对比访问控制
- 用 attach 模式在已登录会话上做运行时 PoC

## 场景标签

`浏览器自动化` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L3: > A **Chrome/Chromium Model Context Protocol (MCP) server** for offensive-security
> L4: > runtime PoC testing — built for AI agents (Claude, OpenCode, Cursor, etc.) to
> L94: node server.mjs        # starts the MCP server on stdio

## 星数曲线

```mermaid
xychart-beta
    title "Gabson0x/offsec-browser 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 24 --> 53
    line [26, 43, 44, 46, 47, 50, 51]
```

2026-12-21 26 → 2027-01-01 51（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `832c0c0a5f17` · [字段定义](../../DATASET.md)*
