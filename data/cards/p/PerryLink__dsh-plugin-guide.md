# PerryLink/dsh-plugin-guide

⭐ 75 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-plugin-guide) · [官网](https://www.npmjs.com/package/dsh-plugin-guide) · 个人维护 · 中文 README

**面向 DSH 插件开发者的质量检查指南与 agent 技能包**

dsh-plugin-guide 是 DSH（DeepSeek Harness）插件的指南层包，安装后向宿主注册一个按需加载的 agent 技能（SKILL.md + docs）。内容为 ENTRY/FLOW/BOOST 三层问题地图、检查路由与证据规则，自身不判定、不打分、不排名，将一致性检查路由到 dsh-standards。不调用模型，无构建步骤，权限仅声明 filesystem:read。0.3.x 旧版本线已标记 deprecated，构建/脚手架能力迁至 dsh-primer。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ENTRY/FLOW/BOOST 三层问题地图与检查路由
- 注册按需加载的 agent 技能，不占常驻上下文
- 证据规则区分 static/runtime/not-run 与 pass
- 无构建步骤，权限仅 filesystem:read，不发网络请求

## 适用场景

- 为 DSH 插件开发自查 ENTRY/FLOW/BOOST 三层质量问题
- 让 agent 按指南对插件目录给出 ENTRY 结论
- 查阅宿主版本差异与插件扩展形态文档

## 场景标签

 · 领域:开发者工具/插件生态

## 证据(README 行号)

> L33: `dsh-plugin-guide` 是 DSH 插件的**指南层**：它解释要检查什么、为什么重要，以及判定应该由哪个工具负责。安装后它向宿主注册一个按需加载的 agent 技能，技能正文就是 `SKILL.md`，其中的相对引
> L97: - **检查路由** —— 本包只解释与分流：一致性检查交给 `dsh-standards`，规则文本查 `dsh-plugin-spec`，要搭新插件去找 `dsh-primer`（旧的 `dsh-plugin-dev` CLI
> L219: |模型|不调用模型：技能文本由宿主注入上下文，无额外模型能力要求|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-plugin-guide 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-10", "2026-12-23"]
    y-axis "stars" 70 --> 76
    line [71, 72, 73, 74, 75, 75]
```

2026-11-24 71 → 2026-12-23 75（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `fd8c9c0b6e7e` · [字段定义](../../DATASET.md)*
