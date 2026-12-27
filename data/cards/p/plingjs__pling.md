# plingjs/pling

⭐ 122 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/plingjs/pling) · [官网](https://plingjs.dev) · 组织维护 · 中文 README

**为现有 Web 应用接入可调用页面操作的 AI 助手框架**

面向已有 Web 应用的前端框架库：开发者声明希望助手使用的页面动作、记录与状态，助手通过应用自身控件与业务逻辑执行操作，校验、授权与最终结果仍由应用掌控。按框架分包提供 Vue 3/React/Vue 2.7/Vanilla(jQuery) 适配器与助手 UI，核心包含 agent 循环、上下文组装、确认机制、Agent Surface 发现/调用协议、WebSocket 会话传输，以及 Node 端模型网关负责密钥、鉴权、限额与审计。当前为 0.1.0-alpha 预览版，API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 Vue 3/React/Vue 2.7/原生 JS 与 jQuery 的适配器接入
- Agent Surface 供外部 agent 发现并调用应用暴露的能力
- 模型网关管理密钥、鉴权、限额与审计，密钥保留在服务端
- 应用自行决定哪些动作需要确认，支持交接与委托配置

## 适用场景

- 给现有 Vue/React 应用加一个能操作页面的 AI 助手
- 让外部授权 agent 通过标准协议调用应用内的选定功能
- 在需要人工确认与审计的场景中受控地执行 AI 任务

## 场景标签

`Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Pling adds an AI assistant to an existing web application. Declare the actions,
> L50: |`@plingjs/core`|Framework-neutral registry, policy, execution, and evidence primitives|
> L56: |`@plingjs/surface-gateway`|Reference Node transport and control plane for page sessions, pairing, MCP, scope, revo

## 星数曲线

```mermaid
xychart-beta
    title "plingjs/pling 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-16", "2026-12-20", "2026-12-27"]
    y-axis "stars" 121 --> 127
    line [126, 123, 122, 122]
```

2026-11-28 126 → 2026-12-27 122（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4ed6ba4c271c` · [字段定义](../../DATASET.md)*
