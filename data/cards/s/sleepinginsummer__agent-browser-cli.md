# sleepinginsummer/agent-browser-cli

⭐ 655 · Rust · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/sleepinginsummer/agent-browser-cli) · [官网](https://www.npmjs.com/package/@sleepinsummer/agent-browser-cli) · 个人维护 · 中文 README

**让 AI Agent 接管真实 Chrome 浏览器的 Rust 命令行工具**

通过轻量 Chrome 扩展连接用户日常使用的 Chrome，把已有登录态、Cookie、多 Profile 标签页暴露为一组 Rust 命令行工具，供 Codex、Claude Code、OpenCode、pi 等 AI Agent 调用。核心路径采用本地常驻 daemon 与增量快照，支持页面 JS 执行、语义定位、批量操作、接口校验、截图等。以 npm 全局安装分发，含各平台预编译二进制，也可 cargo 从源码构建；依赖 Chrome 扩展配合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 复用真实 Chrome 登录态与 Cookie，免重开浏览器
- Rust 原生入口 + 本地 daemon，提供毫秒级命令响应与按需 Token 压缩读取
- 支持 batch 多步执行、--match-request 同路径并发接口校验与幂等回执
- 提供 Agent Skill（SKILL.md）与 AI 一句话安装流程

## 适用场景

- 让 AI 操作已登录的业务后台并提交复杂表单
- 前端调试时抓接口请求、校验返回值与截图
- 多标签页批量巡检与页面内容采集
- 沉淀可复用的浏览器操作工作流

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L24: `agent-browser-cli` 通过一个轻量 Chrome 扩展（`assets/browser_bridge`）连上你日常正在用的 Chrome，把你已有的登录态、Cookie、多 Profile 标签页直接变成一组**
> L57: - **帮 AI 操作真实业务后台**：管理后台、ERP、低代码平台、审批单、复杂表单提交，直接复用你已经登录好的账号。
> L62: ## AI 一句话安装

## 星数曲线

```mermaid
xychart-beta
    title "sleepinginsummer/agent-browser-cli 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 648 --> 656
    line [650, 652, 651, 650, 651, 650, 649, 650, 651, 655, 655]
```

2026-12-03 650 → 2027-01-02 655（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c81305b0d074` · [字段定义](../../DATASET.md)*
