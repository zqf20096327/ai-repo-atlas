# pernalin9/codex-remote-mcp

⭐ 3 · TypeScript · 推送 2026-12-07 · [GitHub](https://github.com/pernalin9/codex-remote-mcp) · 个人维护 · 中文 README

**将本机 Codex 封装为远程 MCP 的双 Agent 协作桥**

在 Windows / macOS 本机将 Codex 封装为 MCP 服务的桥接工具：上游 AI（如 Gemini 网页端）负责需求梳理与方案设计，本机 Codex 执行读码、改码与运行验证。支持网页端预览本机图片/PDF/音视频、附件与成品双向回传、Codex 桌面端同会话协同、自动上下文剪枝分叉、跨项目历史反查；仅监听回环地址，默认只读沙箱。远程接入需自备公网 HTTPS 入口（Cloudflare Tunnel/Tailscale/VPS 反代），本地编程 Agent 可免隧道直连。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gemini 网页端远程调用本机 Codex 读码、改码、跑测试
- 本机文件预览与双向传输，配合 Gemini Canvas 实时画布
- Codex 桌面端同会话协同与上下文自动剪枝分叉
- 分层安全边界：回环监听、短码绑定、默认只读沙箱

## 适用场景

- 在 Gemini 网页端远程操作家里的代码仓库
- 派发只读评审让本机 Codex 核对方案的事实与边界条件
- 让 Antigravity、Cursor 等本地 Agent 免隧道接入 Codex 协同

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3: 将本机 **Codex** 封装为远程 MCP 服务的个人双 Agent 协作桥（支持 Windows / macOS）。项目面向 **Gemini 网页端** 做了深度适配，同时也支持其他远程 MCP 客户端，以及 Antigra
> L21: - **适配本地编程 Agent 直连**

## 星数曲线

```mermaid
xychart-beta
    title "pernalin9/codex-remote-mcp 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b40b22dcda87` · [字段定义](../../DATASET.md)*
