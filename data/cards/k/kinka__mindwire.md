# kinka/mindwire

⭐ 6 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/kinka/mindwire) · [官网](https://kinka.github.io/mindwire/) · 个人维护 · 中文 README

**让 AI 智能体调用网页函数而非点击像素的前端 SDK**

面向 Web 开发者的浏览器内智能体接入套件：业务页声明「页面技能」，智能体通过 postMessage 直接调用页面函数，使用用户在该页面的登录态执行并经后端常规鉴权。关键机制包括写操作逐次审批卡（fail-closed）、页面内限流（默认每分钟 10 次）、x-mindwire-source 请求头供后端识别与收权。提供两条传输：同浏览器 postMessage 的 MindWire 与经 MCP 中继接入远端智能体的 PageWire。按 npm 子路径分层提供 core/page/agent/runtime/chat/console 等模块，中继服务需 Node ≥ 20。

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

- 写操作逐次审批 + 页面内限流 + 后端可识别请求头三道约束
- 技能用用户登录态执行，不给智能体发服务账号或长期令牌
- 同一技能规范两条传输：浏览器内 postMessage 与 MCP 中继（配对码/发现/宿主绑定路由）
- 技能超 12 个按领域收起，可用性 state 作为隐藏上下文附给模型

## 适用场景

- 在业务系统页面内嵌智能体，代办工单、退款等页面操作
- 企业安全评审难以通过时，以纯前端方式接入智能体
- 让远端 MCP 客户端通过中继操作网页应用

## 场景标签

`浏览器自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: 业务页声明几个「页面技能」，智能体就能读页面上的数据、在页面上办事，用的是用户在那个页面的登录态。同一套技能规范有两条传输：
> L44: packages/mindwire/        @kinka/mindwire：技能规范（core）、页面 SDK、浏览器智能体运行时、对话面板与控制台
> L58: |`@kinka/mindwire/runtime`|智能体运行时 `AgentRuntime`：模型直连（Anthropic Messages / OpenAI Responses / Chat Completions，或经宿主

## 星数曲线

```mermaid
xychart-beta
    title "kinka/mindwire 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-09 3 → 2026-12-18 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `669ad68a451f` · [字段定义](../../DATASET.md)*
