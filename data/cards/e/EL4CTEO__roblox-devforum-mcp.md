# EL4CTEO/roblox-devforum-mcp

⭐ 16 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/EL4CTEO/roblox-devforum-mcp) · [官网](https://www.npmjs.com/package/@el4cteo/roblox-devforum-mcp) · 个人维护

**给 AI 编码代理接入 Roblox 开发者论坛与官方文档的 MCP 服务器**

以 Rust 编写的 MCP 服务器，为 AI 编码代理提供 11 个只读工具：搜索开发者论坛与 bug 报告、以 Markdown 读取主题与回复、检索官方 creator 文档、查询引擎 API 签名与弃用状态、检查 API 健康度、获取平台变更与周报。无需 API key 与登录，单二进制启动约 12 ms、占内存约 6 MB，输出带来源 URL 且控制在 token 预算内。面向 Roblox/Luau 开发者，供 Claude Code、DeepSeek Harness 等任意 MCP 客户端接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个只读工具覆盖论坛搜索、bug 检索、文档检索与 API 健康检查
- 无需 API key、无需登录，单 Rust 二进制启动约 12 ms、约 6 MB 内存
- 支持 Claude Code、DeepSeek Harness 及任意 MCP 客户端接入
- 输出 Markdown 并附来源 URL，控制在 token 预算内

## 适用场景

- 写 Luau 前确认某 bug 是否已被报告并读取已采纳答案
- 调用 API 前核验其签名、安全级别与弃用状态
- 排查平台变更导致的『上周还能用』问题

## 场景标签

 · 领域:游戏开发/开发者工具

## 证据(README 行号)

> L9: An MCP server that gives your AI coding agent the **Roblox DevForum** and the **official creator docs**: check if a 
> L16: claude mcp add roblox-devforum -- npx -y @el4cteo/roblox-devforum-mcp

## 星数曲线

```mermaid
xychart-beta
    title "EL4CTEO/roblox-devforum-mcp 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-19", "2027-01-02"]
    y-axis "stars" 12 --> 17
    line [13, 15, 16, 16]
```

2026-12-04 13 → 2027-01-02 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d49a24ab1e29` · [字段定义](../../DATASET.md)*
