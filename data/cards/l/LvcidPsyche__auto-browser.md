# LvcidPsyche/auto-browser

⭐ 928 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/LvcidPsyche/auto-browser) · [官网](https://github.com/LvcidPsyche/auto-browser) · 个人维护

**给 MCP 客户端与 LLM agent 提供可人工接管的浏览器控制面**

以 MCP 服务器形式暴露共享的 Playwright 浏览器会话，提供截图、DOM 摘要、OCR 摘录、标签页控制、下载与网络检查等工具；支持人工经 noVNC 接管同一会话、可复用的登录 auth profile、审批门与审计事件、PII 清洗及 Ed25519 签名的 Witness 凭证链。通过 Docker Compose 本地部署，兼容 HTTP/stdio 两种 MCP 接入与 REST 直调。明确声明不做验证码破解与未授权抓取。1.19.1 之前的镜像已不再提供。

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

- MCP over HTTP 与 stdio 桥两种接入方式，兼容任意 MCP 客户端
- noVNC 人工接管同一浏览器会话
- 命名 auth profile 登录一次、后续会话复用
- 审批门、PII 清洗与 Ed25519 签名凭证链等安全机制

## 适用场景

- 为需要真实浏览器的 MCP agent 工作流提供浏览器工具
- 内部后台与管理工具的自动化操作
- 操作员协助的 QA 与浏览器调试
- 登录一次、多会话复用的账号工作流

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: Auto Browser is an MCP-native browser control plane for authorized workflows. It gives MCP clients, LLM agents, and
> L30: - **MCP-native from day one.** The browser surface is already packaged as an MCP server instead of bolted on after 
> L25: - any MCP client that can talk HTTP or stdio

## 星数曲线

```mermaid
xychart-beta
    title "LvcidPsyche/auto-browser 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-21"]
    y-axis "stars" 925 --> 931
    line [930, 929, 927, 928, 927, 926, 927, 928, 929, 928, 928]
```

2026-11-22 930 → 2026-12-21 928（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `868bcbec552e` · [字段定义](../../DATASET.md)*
