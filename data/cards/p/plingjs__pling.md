# plingjs/pling

⭐ 122 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/plingjs/pling) · [官网](https://plingjs.dev) · 组织维护 · 中文 README

**给现有 Web 应用声明式接入 AI 助手的框架**

Pling 通过声明式方式向既有 Web 应用添加 AI 助手：开发者声明动作、记录与状态，助手调用应用自身的控件与业务逻辑，应用保留校验、授权与最终结果控制。包体系拆分为核心注册/策略/执行、Agent 循环、Agent Surface（describe/invoke）、网关（MCP、会话、审计）、跨设备任务连续性及 Vue 3/Vue 2.7/React/vanilla 适配器。模型密钥要求保存在服务端网关。当前为 0.1.0-alpha 预览版，API 可能变动。不是通用浏览器自动化 agent，也不替代后端授权。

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

- 声明动作/记录/状态，助手复用页面既有处理逻辑与确认门
- 多前端适配器：Vue 3、Vue 2.7、React、vanilla/jQuery
- Node 模型网关管理密钥、认证、限额与审计
- Agent Surface 支持外部 agent 发现与调用已授权能力

## 适用场景

- 为已有 Vue/React 应用添加页内 AI 助手
- 让外部 agent 按授权范围调用应用能力
- 密钥不出服务端的前提下托管助手对话

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Pling adds an AI assistant to an existing web application. Declare the actions,
> L50: |`@plingjs/core`|Framework-neutral registry, policy, execution, and evidence primitives|
> L56: |`@plingjs/surface-gateway`|Reference Node transport and control plane for page sessions, pairing, MCP, scope, revo

## 星数曲线

```mermaid
xychart-beta
    title "plingjs/pling 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-16", "2026-12-20", "2026-12-30"]
    y-axis "stars" 121 --> 127
    line [126, 123, 122, 122]
```

2026-12-01 126 → 2026-12-30 122（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7ba1fcc01937` · [字段定义](../../DATASET.md)*
