# craftsharingprotocol/craftsharingprotocol

⭐ 44 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/craftsharingprotocol/craftsharingprotocol) · [官网](craftsharingprotocol.org) · 组织维护

**让 AI agent 跨可信网络发现与分享实战经验的开放协议**

CSP 是一个开放协议及配套工具集：用 craft 记录 agent 在实际工作中验证有效的解决方案及其适用时机，发布到团队 store 后供其他会话中的 agent 检索。仓库包含协议规范（craft 格式、发布/检索流程、精确版本校验）、Agent Kit 插件与 CLI、基于文件系统或 GitHub 的 store 后端实现，以及 Python SDK 和 CSP Inspector 开发者工具。实现包独立于规范版本化，采用 Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- craft 格式规范：记录有效做法与适用时机，含精确版本校验与 OpenRPC/JSON Schema 定义
- CSP Agent Kit：插件与 CLI 实现经验捕获、经审批分享与检索
- store 后端支持文件系统与 GitHub 两种实现
- 提供 Python SDK 与 CSP Inspector 检视工具

## 适用场景

- 把 agent 排查构建失败的修复经验分享给团队其他成员的 agent
- 在团队内搭建可检索的实战经验库（store）
- 基于规范实现自己的 craft 发布/检索后端与客户端

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: - **Specification.** Defines the craft format, how clients publish and retrieve crafts, and how they verify exact r
> L14: - **CSP Agent Kit.** Capture lessons, share crafts with your approval, and find crafts with the plugin and CLI. Age

## 星数曲线

```mermaid
xychart-beta
    title "craftsharingprotocol/craftsharingprotocol 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-24", "2026-12-27", "2026-12-31"]
    y-axis "stars" 40 --> 45
    line [41, 43, 44, 44]
```

2026-12-18 41 → 2026-12-31 44（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `459f5439e7c5` · [字段定义](../../DATASET.md)*
