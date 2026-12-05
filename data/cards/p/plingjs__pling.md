# plingjs/pling

⭐ 126 · TypeScript · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/plingjs/pling) · [官网](https://plingjs.dev) · 组织维护 · 中文 README

**给 Web 应用声明 agent 能力边界的开放接口层**

Pling 提供 Web 应用与 agent 运行时之间的受控接口层：应用主动声明允许 agent 检查与执行的操作（动作、记录、区域、只读状态），agent 通过与人相同的控件和业务逻辑执行，校验、授权、状态与最终决定权保留在应用侧。仓库以 pnpm monorepo 组织，拆分为 core、agent、surface、surface-gateway 等 13 个 npm 包，提供 Vue 3/React/Vue 2/原生 JS 适配器与助手 UI，`pling.surface/0.1` 协议定义外部 agent 的 describe/invoke 契约。当前为 0.1.0-alpha 版本，API 可能变动；入门示例使用确定性脚本模型，无需 provider key。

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

- 应用声明式命名 agent 可执行的操作，而非从 DOM 选择器猜测
- `pling.surface/0.1` 协议定义外部 agent 的 describe/invoke 契约
- surface-gateway 提供 WebSocket 会话、MCP、作用域、撤销与审计
- 提供 Vue 3 / React / Vue 2.7 / 原生 JS 四类前端适配器

## 适用场景

- 为现有 Web 应用添加受控的 agent 操作接口
- 在 agent 自动化中保留确认、授权与审计边界
- 构建跨设备任务连续性的 agent 会话（HTTP/delegation）

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Pling is an open capability layer for web applications. A page declares what an
> L11: layer. It provides a bounded, auditable interface between a web application and
> L40: |`@plingjs/surface-gateway`|Reference Node transport and control plane for page sessions, pairing, MCP, scope, revo

## 星数曲线

```mermaid
xychart-beta
    title "plingjs/pling 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-12-05"]
    y-axis "stars" 12 --> 136
    line [22, 59, 92, 117, 121, 126, 126]
```

2026-11-08 22 → 2026-12-05 126（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `3829a69d0ca4` · [字段定义](../../DATASET.md)*
