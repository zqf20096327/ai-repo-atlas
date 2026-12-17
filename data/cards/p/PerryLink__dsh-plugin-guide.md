# PerryLink/dsh-plugin-guide

⭐ 75 · JavaScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/PerryLink/dsh-plugin-guide) · [官网](https://www.npmjs.com/package/dsh-plugin-guide) · 个人维护 · 中文 README

**DSH 插件质量检查的三层指南：教 agent 问对问题**

面向 DSH（DeepSeek Harness）插件开发者的指南层包：以 ENTRY/FLOW/BOOST 三层问题清单解释插件质量要检查什么、为什么重要，并通过 agent 技能（SKILL.md）按需注入宿主上下文。自身不做认证、不打分、不排名，判定路由到 dsh-standards 工具执行；安装即向 skills 服务注册一条 effect，卸载即撤销。要求 Node 24+ 宿主环境，不调用模型、不发网络请求，权限仅 filesystem:read。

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

- ENTRY/FLOW/BOOST 三层检查地图与证据规则（static≠runtime，not-run≠pass）
- 以 SKILL.md 形式注册按需加载的 agent 技能，不占常驻上下文
- 检查路由到 dsh-standards，规则文本归 dsh-plugin-spec
- 无配置键、无构建步骤，index.js 即发布产物

## 适用场景

- 开发 DSH 插件前对照三层清单自查要检查什么
- 让 agent 用技能审查某个插件并输出 ENTRY 结论
- 为插件质量报告区分已测证据与 not-run 状态

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: DSH 插件的指南层——解释要检查什么、为什么重要、判定归谁；自身不做认证、不打分、不排名，只把检查路由到 `dsh-standards`。
> L33: `dsh-plugin-guide` 是 DSH 插件的**指南层**：它解释要检查什么、为什么重要，以及判定应该由哪个工具负责。安装后它向宿主注册一个按需加载的 agent 技能，技能正文就是 `SKILL.md`，其中的相对引
> L216: |模型|不调用模型：技能文本由宿主注入上下文，无额外模型能力要求|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-plugin-guide 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-10", "2026-12-17"]
    y-axis "stars" 68 --> 76
    line [69, 70, 71, 72, 73, 74, 75, 75]
```

2026-11-18 69 → 2026-12-17 75（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3168cadf0dea` · [字段定义](../../DATASET.md)*
