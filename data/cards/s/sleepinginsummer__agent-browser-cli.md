# sleepinginsummer/agent-browser-cli

⭐ 651 · Rust · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/sleepinginsummer/agent-browser-cli) · [官网](https://www.npmjs.com/package/@sleepinsummer/agent-browser-cli) · 个人维护 · 中文 README

**让 AI Agent 接管真实 Chrome 登录态的 Rust 命令行工具集**

通过一个轻量 Chrome 扩展连接用户日常使用的 Chrome，把已有登录态、Cookie、多 Profile 标签页封装为一组 Rust 原生 CLI 命令，供 Codex、Claude Code、OpenCode、pi 等 AI Agent 调用。核心路径用 Rust 原生入口加本地常驻 daemon 与增量快照实现，支持页面 JS 执行、语义定位、视口/增量快照、接口请求校验、批量原子操作、跨域 iframe、截图与文件上传。npm 全局安装并自动链接平台二进制，也可 cargo 从源码构建。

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

- 复用真实 Chrome 的登录态与 Cookie，无需新开空白浏览器
- Rust 原生入口 + 本地 daemon + 增量快照，支持按需取视口/控件/增量以降低 Token 消耗
- --match-request/--expect-json 做同路径并发接口校验，batch 原子执行并返回回执
- 随仓库提供 SKILL.md 的 Agent Skill 集成方式

## 适用场景

- 让 AI Agent 操作已登录的管理后台、ERP 或复杂表单
- 前端调试时抓取控制台报错、校验接口返回并截图
- 多标签页并发扫描、跨页正文搜索与巡检采集
- 把重复网页操作沉淀为可复用 workflow

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L24: `agent-browser-cli` 通过一个轻量 Chrome 扩展（`assets/browser_bridge`）连上你日常正在用的 Chrome，把你已有的登录态、Cookie、多 Profile 标签页直接变成一组**
> L64: 把下面这句话直接发给你的 AI（Codex / Claude Code / OpenCode / pi）：
> L75: npm install -g @sleepinsummer/agent-browser-cli

## 星数曲线

```mermaid
xychart-beta
    title "sleepinginsummer/agent-browser-cli 星数(近 11 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 648 --> 653
    line [651, 650, 652, 651, 650, 651, 650, 649, 650, 651, 651]
```

2026-12-01 651 → 2026-12-31 651（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6e1b69faffee` · [字段定义](../../DATASET.md)*
