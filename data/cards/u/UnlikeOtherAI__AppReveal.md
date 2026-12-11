# UnlikeOtherAI/AppReveal

⭐ 35 · Swift · MIT · 推送 2026-11-12 · [GitHub](https://github.com/UnlikeOtherAI/AppReveal) · 组织维护

**调试版内嵌 MCP 服务器，让 LLM agent 检查与控制原生应用**

以框架/库形式嵌入 iOS、macOS、Android、Flutter、React Native 及 Windows 应用的 debug 构建，应用内启动 MCP HTTP 服务器并通过 mDNS 在局域网广播，供外部 MCP 客户端（Claude、SDK、curl 等）调用工具。工具覆盖 UI 检查与操作（元素树、点击、输入、截图、导航）、应用状态与诊断（状态快照、导航栈、feature flags、网络流量、日志）、WebView DOM 检查与交互，以及批量操作。代码仅编译进 debug 构建，release 构建无痕；MCP POST 需会话令牌，仅限本地网络。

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

- 跨平台 MCP 工具集：UI 操作、状态快照、导航栈、网络流量、日志诊断
- WebView DOM 检查与 CSS 选择器交互，含省 token 的摘要类查询
- 批量操作工具支持单次调用执行多步并按时序延迟
- 代码仅进 debug 构建，release 无生产足迹；会话令牌鉴权、敏感头脱敏

## 适用场景

- 让 LLM agent 调试与自动化测试移动/桌面原生应用
- 读取应用运行时状态、feature flags 与网络请求排障
- 对含 WebView 的应用做结构化 DOM 级检查与交互
- 用 CLI 发现局域网内 MCP 服务并发送 MCP 请求

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Debug-only in-app MCP server for iOS, macOS, Android, Flutter, React Native, and Windows app stacks. Lets LLM agents
> L20: 1. App calls `AppReveal.start()` in a debug build
> L284: - MCP POST requests require a generated per-session token; unauthenticated `GET /health` is available for diagnost

## 星数曲线

```mermaid
xychart-beta
    title "UnlikeOtherAI/AppReveal 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-12-02", "2026-12-11"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-12 34 → 2026-12-11 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `476569061994` · [字段定义](../../DATASET.md)*
