# thunder-id/skills

⭐ 35 · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/thunder-id/skills) · 组织维护

**为开发者提供的 ThunderID 接入 Agent 技能集**

面向使用 ThunderID（身份认证服务）的开发者的 Agent 技能与插件集合：将安装启动服务、运行 B2C 登录演示、AgentID AI 代理认证演示，以及 React/Next.js/Express/Vue/Nuxt/Node/iOS/Android/Flutter 等平台的 SDK 接入流程封装为技能，通过 Claude Code 插件市场、Codex 插件市场或 Open Agent Skills CLI 安装，用户用自然语言向 Agent 提出需求后由其调用对应技能完成操作。采用 Apache License 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖安装、演示与 11 个平台的 SDK 接入技能
- 支持 Claude Code 与 Codex 两种插件市场安装方式
- 支持通过自然语言指令触发对应技能

## 适用场景

- 新项目中让 Agent 自动安装并启动 ThunderID 服务
- 让 Agent 生成演示应用体验登录与 AI 代理认证流程
- 在 React/Next.js/Vue 等应用中让 Agent 协助接入认证 SDK

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: /plugin marketplace add thunder-id/skills
> L31: |`thunderid-install`|Install and start the ThunderID server|New projects, initial setup|
> L34: |`thunderid-integrate-react`|`@thunderid/react`|React apps|

## 星数曲线

```mermaid
xychart-beta
    title "thunder-id/skills 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-10 35 → 2026-12-09 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `6b6d7bf74b2e` · [字段定义](../../DATASET.md)*
