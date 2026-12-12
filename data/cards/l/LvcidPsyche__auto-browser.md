# LvcidPsyche/auto-browser

⭐ 929 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/LvcidPsyche/auto-browser) · [官网](https://github.com/LvcidPsyche/auto-browser) · 个人维护

**给 MCP/LLM agent 提供带人工接管的真实浏览器控制面**

MCP 原生的浏览器控制平面：为 MCP 客户端、LLM agent 与运维人员提供共享的 Playwright 浏览器，支持人工接管（noVNC）、可复用的登录态 auth profile、审批门、审计事件、PII 清洗与 Ed25519 签名的 Witness 证据链。通过 HTTP MCP、stdio 桥（uvx auto-browser-mcp）或 REST API 接入，Docker Compose 本地部署，亦提供 GHCR 预构建镜像与 Codespaces 演示。声明仅用于授权工作流，不含验证码破解与未授权抓取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP over HTTP、stdio 桥与 REST API 三种接入方式
- noVNC 人工接管与审批门、审计事件等安全机制
- 保存命名 auth profile，后续会话免重复登录
- Ed25519 签名的 Witness 证据链，可用独立脚本离线验证

## 适用场景

- 让 Claude Code/Cursor 等 agent 操作真实浏览器完成任务
- 运维人员在内网后台需要人工接管的自动化流程
- 登录一次后复用登录态的账号工作流
- 运维辅助的 QA 与浏览器调试

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: Auto Browser is an MCP-native browser control plane for authorized workflows. It gives MCP clients, LLM agents, and
> L25: - any MCP client that can talk HTTP or stdio
> L30: - **MCP-native from day one.** The browser surface is already packaged as an MCP server instead of bolted on after 

## 星数曲线

```mermaid
xychart-beta
    title "LvcidPsyche/auto-browser 星数(近 11 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 925 --> 931
    line [927, 929, 930, 929, 927, 928, 927, 926, 927, 928, 928]
```

2026-11-13 927 → 2026-12-12 928（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `a15508fe4984` · [字段定义](../../DATASET.md)*
