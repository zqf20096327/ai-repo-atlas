# microsoft/github-advisory-mcp

⭐ 10 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/microsoft/github-advisory-mcp) · 组织维护

**供 AI 客户端查询 GitHub 安全公告的 MCP 服务器**

微软开源的 MCP 服务器，对本地克隆的 github/advisory-database（约 37 万文件）提供语义检索与查询工具，暴露 list_advisories 与 get_advisory 两个 MCP 工具，支持按生态、严重级、CVE/GHSA ID、CWE、日期等过滤；提供 stdio 与 HTTP（默认 18006 端口）两种传输方式，附带本地 REST API（18005 端口）。面向在 VS Code Copilot 等 MCP 客户端中使用安全公告查询的开发者，TypeScript 实现，npm 构建运行，数据库首次使用时自动克隆并经 git pull 更新。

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

- 两个 MCP 工具：list_advisories（多条件过滤与分页）与 get_advisory
- stdio 与 HTTP 流式两种传输模式，另带本地 REST API
- Zod schema 参数校验、只读数据库访问、会话超时隔离
- 首次调用自动克隆公告数据库，启动时 git pull 自动更新

## 适用场景

- 在 Copilot Chat 中查询 npm/pip 生态的高危安全公告
- 将公告检索与其他 MCP 工具组合定位并分诊漏洞代码路径
- 按 GHSA/CVE ID 获取特定公告详情用于依赖审计

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: MCP server for querying GitHub Security Advisories from a local cloned advisory database.
> L10: │ MCP Server (stdio or HTTP)          │  Port: 18006 (HTTP mode)
> L235: and an HTTP rate-limiting snippet are in docs/integration.md.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/github-advisory-mcp 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-04"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-02 10 → 2026-12-04 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `247cbdd18216` · [字段定义](../../DATASET.md)*
