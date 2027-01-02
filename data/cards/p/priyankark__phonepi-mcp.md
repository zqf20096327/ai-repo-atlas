# priyankark/phonepi-mcp

⭐ 40 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/priyankark/phonepi-mcp) · [官网](https://www.phonepimcp.com/) · 个人维护

**MCP 服务器+手机伴生应用：让桌面 AI 工具远程操作手机**

由 MCP 服务器与手机伴生应用组成的工具集：桌面端 MCP 服务器通过本地网络与手机应用配对，向 Cursor、Claude Desktop 等 MCP 客户端暴露 23+ 个工具，覆盖短信、电话、联系人、剪贴板、通知、电量查询、找手机响铃等设备操作。服务器完全本地托管、开源，仅接受私有网络/回环/Tailscale 地址连接；手机链路未加密，需自行配置 IP 白名单或 Tailscale。安装与详细文档位于 phonepimcp.com。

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

- 通过 MCP 协议向桌面 AI 客户端暴露 23+ 个手机操作工具
- 服务器本地托管、全开源，无第三方远程服务器参与连接
- 仅接受私有网络/回环/Tailscale 连接，支持 PHONEPI_ALLOWED_IPS/HOST 白名单
- Android 支持后台服务保持连接，断线后自动重试

## 适用场景

- 在 Cursor 或 Claude Desktop 里用自然语言给手机发短信、打电话
- 通过 AI 助手查手机电量、设置提醒、查找手机位置
- 在桌面与手机之间共享剪贴板和笔记片段

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A powerful MCP server and companion app that allows you to manage and control your phone remotely using natural lang
> L19: - You are completely in charge around hosting the MCP server locally. The code is completely open source.

## 星数曲线

```mermaid
xychart-beta
    title "priyankark/phonepi-mcp 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 39 --> 41
    line [40, 40]
```

2026-12-04 40 → 2027-01-02 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6342393623ca` · [字段定义](../../DATASET.md)*
