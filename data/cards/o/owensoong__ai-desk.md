# owensoong/ai-desk

⭐ 3 · Swift · MIT · 推送 2026-12-30 · [GitHub](https://github.com/owensoong/ai-desk) · 个人维护 · 中文 README

**把 Chrome 标签页交接给 AI 代理代为操作的桥接工具**

由 macOS/Windows 桌面助手、Chrome MV3 扩展与本地 stdio MCP 服务组成的工具：用户将已登录、填写到一半的网页标签页交接给 AI 客户端，由其代为读取、检查和填写表单，期间用户可继续使用电脑；提供只读/智能填表/全权托管三种模式，带虚拟指针、分批撤回与敏感项拦截。通过 MCP 协议连接 Codex CLI、Claude Code、Cursor、Windsurf、Antigravity 等客户端，桌面包运行无需 Node.js 或 Go。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 12 个 Chrome 工具通过 MCP 供 AI 客户端调用（读取/填写/点击/撤回等）
- 三种交接模式分级授权，默认模式拦截提交、付款和删除操作
- 本机 Unix socket/命名管道 + Native Messaging 架构，不开远程调试端口、不读 Cookie
- 兼容腾讯 Tea、Ant Design、Element Plus 等常见自定义下拉框控件

## 适用场景

- 把填写到一半的表单交给 AI 补齐，自己继续用电脑
- 让 AI 检查网页中的漏填项、格式问题与需手填的敏感项
- 在同一登录态下让 AI 代为执行可信的多步网页流程

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: 使用桌面版 Chrome 120+ 和支持本地 stdio MCP 的 AI 客户端。预览版界面为中文。桌面包内含扩展，运行无需 Node.js 或 Go。单独的扩展包仍需同版本助手。
> L75:   A["AI Client"] <--> B["ai-desk mcp"]
> L84: ## 12 个 Chrome 工具

## 星数曲线

```mermaid
xychart-beta
    title "owensoong/ai-desk 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a5535b8838ed` · [字段定义](../../DATASET.md)*
