# ymolic/dsh-lazy-tools

⭐ 3 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ymolic/dsh-lazy-tools) · [官网](https://github.com/ymolic/dsh-lazy-tools#readme) · 个人维护 · 中文 README

**DeepSeek Harness 插件：按会话按需暴露工具以节省上下文**

面向 DeepSeek Harness 的零补丁插件：已安装的大量工具与 MCP server 默认不全量注入，每个模型请求只发送被勾选的工具 schema，其余保持休眠，按需通过 capabilities 工具或可视化管理页启用。提供插件详情页的可视化工具选择器、热保存即时生效、会话指标统计脚本。保留 Harness 原生执行、审批与沙箱流程。要求官方 DSH >=0.2.2-rc.5 <0.2.3-0，Node.js >=24.9.0，安装时须使用 scoped 包名 @ymolic/dsh-lazy-tools。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零补丁：不修改 DSH 源码即可在官方版本上运行
- 可视化工具选择器，默认拦截 0 个工具
- 实测样例中工具 schema 载荷减少 82.2%、未缓存 inputTokens 减少 71.4%
- 保留原生审批、沙箱与取消流程，无通用代理绕过

## 适用场景

- 安装了多个大型 MCP server 后按需启用工具以降低每次请求的 schema 负载
- 通过会话指标脚本量化工具暴露对 token 消耗的影响
- headless 环境下用配置文件预设启用的工具组

## 场景标签

 · 领域:AI 基础设施/插件工具

## 证据(README 行号)

> L9: Zero-patch, session-scoped on-demand exposure of installed DeepSeek Harness tools—with a built-in **Plugin Detail Pa
> L12: > **Works out of the box on official DeepSeek Harness (`>=0.2.2-rc.5 <0.2.3-0`)** — no core source modifications or

## 星数曲线

```mermaid
xychart-beta
    title "ymolic/dsh-lazy-tools 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-16", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 5
    line [3, 4, 3, 3]
```

2026-12-06 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `584b4cf334ad` · [字段定义](../../DATASET.md)*
