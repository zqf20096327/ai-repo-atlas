# riiicil/rj-musmul

⭐ 3 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/riiicil/rj-musmul) · 个人维护

**管理 muse.ai 账号与 AI 工作流的 Windows 本地工作站**

基于 Electron 45 + Node 22 TypeScript 的本地优先 Windows 桌面应用，围绕 muse.ai 服务提供六个功能区：账号隔离浏览分区与代理路由（WireGuard/Xray/SSH/SOCKS5）、AI 员工工作流（Noise XX 网关、SOUL.md/MEMORY.md 工作区）、图像与视频生成队列、REST/MCP/OAuth 集成中心、群聊工作室，以及隐私隔离与加密备份设置。Windows x64 提供安装包与便携版，开发者需 Node 22+ 与 pnpm 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 账号级隔离浏览器分区，可绑定 WireGuard/Xray/SSH/SOCKS5 代理并 fail-closed 路由
- Agent API：35 条 REST 路由 + 33 工具 MCP 服务器 + OAuth 2.1 (PKCE)
- Studio 提供图像/视频生成队列、批量 CSV 导出与视频扩展链
- 零遥测声明，密钥经 OS safeStorage 加密并做日志脱敏

## 适用场景

- 在一台 Windows 机器上隔离管理多个 muse.ai 账号
- 通过代理路由与分区隔离保护账号访问
- 用 AI 员工工作流执行自主任务并导出工作区
- 通过本地 REST/MCP API 把账号能力接入其他程序

## 场景标签

`工作流自动化` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L11: Local-first, hardened Windows desktop workstation for managing isolated muse.ai accounts, fail-closed VPN/proxy rou
> L21: - **Studio (`Alt+3`):** Image 2 and Video 2 generation queue with `Auto` staffed rotation, expandable Batches accor
> L23:  - **Agent API:** Loopback REST `/v1` server (35 OpenAPI 3.1 routes), 33-tool stateless Streamable HTTP MCP server,

## 星数曲线

```mermaid
xychart-beta
    title "riiicil/rj-musmul 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `2c2957c8011d` · [字段定义](../../DATASET.md)*
