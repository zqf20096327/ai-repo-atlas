# plingjs/pling

⭐ 122 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/plingjs/pling) · [官网](https://plingjs.dev) · 组织维护 · 中文 README

**给既有 Web 应用声明式接入 AI 助手的框架**

Pling 为已有 Web 应用添加 AI 助手：开发者声明动作、记录与状态，助手调用应用自身的控件与业务逻辑，校验、授权与最终结果仍由应用持有。提供 Vue3/React/Vanilla/Vue2 适配器、Agent Surface 供外部 agent 发现并调用能力、Node 模型网关管理密钥与审计，以及跨设备任务连续性与委托机制。当前为 0.1.0-alpha 预览版，API 可能变更；不支持通用浏览器自动化，声明能力不等于授予执行权限。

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

- 声明式接入：助手复用页面既有 handler、校验与确认门控
- Agent Surface 供授权外部 agent 发现并调用所选能力
- 模型网关托管密钥、鉴权、限额与审计
- 提供 Vue3/Vue2/React/Vanilla/jQuery 多框架适配器

## 适用场景

- 在现有 Web 应用中嵌入可执行页面操作的 AI 助手
- 让外部 agent 在授权范围内调用应用能力
- 需要确认门控与审计的操作型助手场景

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Pling adds an AI assistant to an existing web application. Declare the actions,
> L38: - **External agent integration.** Use Pling's Agent Surface and reference gateway
> L50: |`@plingjs/core`|Framework-neutral registry, policy, execution, and evidence primitives|

## 星数曲线

```mermaid
xychart-beta
    title "plingjs/pling 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-20", "2027-01-01"]
    y-axis "stars" 121 --> 127
    line [126, 123, 122, 122]
```

2026-12-03 126 → 2027-01-01 122（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ea1e0caed7f2` · [字段定义](../../DATASET.md)*
