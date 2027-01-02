# openai/community-plugins

⭐ 88 · JavaScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/openai/community-plugins) · 组织维护

**面向开发者与企业团队的 Codex 插件 Git 市场目录**

由 OpenAI CDE 团队维护的 Codex 插件集合，以 Git 仓库形式作为插件市场：每个插件打包 manifest、安装指南、测试与许可说明，可通过 Codex 客户端的 marketplace add 命令或图形流程添加，支持 sparse paths 按需拉取单个插件目录。收录 Grafana 可观测性、代码评审审计、React Native 迁移 SwiftUI、CAD/CAM 互操作等 8 个插件；仓库不提供企业支持承诺或 SLA，进入官方插件目录需另行评审。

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

- Git-backed 插件市场，支持 sparse paths 按需加载插件目录
- 每个插件含 manifest、安装指南、测试与许可/第三方声明
- 多数插件提供无凭据的合成 fixture 首次运行验证
- 插件声明 Read/Write 权限边界与认证策略（如 ON_USE）

## 适用场景

- 在 Codex 中浏览并按需安装企业场景插件
- 安装前审查插件的权限、端点与许可
- 通过企业 fork 或私有镜像内部分发插件

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: A public, Git-backed marketplace of Codex plugins that developers, prospects,
> L84: codex plugin marketplace add openai/community-plugins \
> L113: Grafana Observability requires Codex and Node.js 22.19 or newer. Its manifest

## 星数曲线

```mermaid
xychart-beta
    title "openai/community-plugins 星数(近 22 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 17 --> 93
    line [23, 24, 25, 26, 27, 28, 29, 31, 36, 38, 50, 67, 69, 70, 71, 73, 78, 80, 81, 82, 87, 87]
```

2026-12-03 23 → 2027-01-02 87（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6e39a80f984b` · [字段定义](../../DATASET.md)*
