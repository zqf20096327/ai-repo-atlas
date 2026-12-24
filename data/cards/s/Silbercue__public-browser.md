# Silbercue/public-browser

⭐ 23 · TypeScript · MIT · 推送 2026-11-18 · [GitHub](https://github.com/Silbercue/public-browser) · [官网](https://www.npmjs.com/package/public-browser) · 个人维护

**让 Claude Code/Cursor 等 MCP 客户端直接驱动 Chrome 的 MCP 服务器**

通过 Chrome DevTools Protocol 直接控制 Chrome 的 MCP 服务器，为 Claude Code、Cursor 等任何 MCP 客户端提供浏览器操作工具；以无障碍树引用定位元素，run_plan 可在单次调用中执行带变量与条件的多步操作，跨源 iframe 与 shadow DOM 可达，失败时返回显式错误与候选引用。另提供 Node 库与 Python 客户端两种无 LLM 的编程接入方式。MIT 许可，无付费层；README 附与 agent-browser 等工具的基准数据及自身短板说明。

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

- 直接走 CDP，无 Playwright 依赖、无扩展桥接、逐步无需 shell 命令
- a11y-tree 稳定元素引用与 run_plan 多步执行，工具定义 <5k tokens
- Node 库与 Python 客户端可在无 LLM 参与下运行同一套工具处理器
- 支持自有 Chrome profile 启动与 --remote-debugging-pipe 管道驱动

## 适用场景

- 让 AI 编码助手自动化浏览器页面读取与表单填写
- 为无 LLM 的决策模型循环提供可编程浏览器驱动
- 在 MCP 客户端中接入浏览器自动化工具

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Lets Claude Code, Cursor and any MCP client drive Chrome. In a blind benchmark on a 30-test page, five runs each, P
> L14: > **Looking for an alternative to agent-browser, Playwright MCP, Chrome DevTools MCP or Browser MCP?** Public Brows
> L21: - **Two ways in without an LLM.** A Node library (`createSession()`) and a Python client (`pip install publicbrowse

## 星数曲线

```mermaid
xychart-beta
    title "Silbercue/public-browser 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-24"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-25 22 → 2026-12-24 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `36658f32450b` · [字段定义](../../DATASET.md)*
