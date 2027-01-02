# gologinapp/gologin-mcp

⭐ 26 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/gologinapp/gologin-mcp) · [官网](gologin.com) · 组织维护

**让 AI 客户端通过对话管理 GoLogin 浏览器指纹与云会话的 MCP 服务器**

基于 Model Context Protocol 的本地服务器，将 AI 客户端连接到 GoLogin API：在对话中创建/查询/更新/删除浏览器 profile、配置代理、刷新指纹、管理文件夹，并在 GoLogin 云端启动/停止浏览器会话与 Cloud Android 手机。工具名由 OpenAPI 规范自动生成，进程经 stdio 运行，本身不提供页面导航、点击或本地 Orbita 启动工具，页面自动化需另接浏览器自动化客户端；云功能依赖有效的 GoLogin 账户与套餐权限。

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

- 由 GoLogin OpenAPI 规范自动生成 MCP 工具，可查询 tools/list 获取当前列表
- 支持云端浏览器会话与 Cloud Android 手机的创建、启动、keep-alive 与停止
- 本地 stdio 进程运行，通过 API_TOKEN 认证
- 已注册官方 MCP Registry（io.github.gologinapp/gologin-mcp）

## 适用场景

- 在 Claude Desktop 或 Cursor 里用自然语言批量管理反检测浏览器 profile
- 为自动化任务按需启动云端浏览器并获取连接 URL
- 创建与调度 Cloud Android 手机用于移动环境会话

## 场景标签

 · 领域:浏览器自动化/AI Agent 基础设施

## 证据(README 行号)

> L6: Manage GoLogin browser profiles, proxies, fingerprints, folders, and cloud browser sessions through AI conversations
> L32: The server communicates over standard input/output (stdio) and waits for an MCP client. It does not open a browser 
> L45: The MCP process runs locally; GoLogin API requests and cloud browser sessions require network access. Cloud availab

## 星数曲线

```mermaid
xychart-beta
    title "gologinapp/gologin-mcp 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-12-03 24 → 2027-01-02 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `be7cd0031ded` · [字段定义](../../DATASET.md)*
