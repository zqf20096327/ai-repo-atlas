# PerryLink/dsh-plugin-guide

⭐ 75 · JavaScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-plugin-guide) · [官网](https://www.npmjs.com/package/dsh-plugin-guide) · 个人维护 · 中文 README

**DSH 插件质量指南：三层问题清单，判定交给 dsh-standards**

DSH 插件生态的指南层包：以 SKILL.md 形式向宿主注册一个按需加载的 agent 技能，正文为 ENTRY/FLOW/BOOST 三层问题清单，解释要检查什么、为什么重要；自身不做认证、不打分、不排名，检查路由到 dsh-standards，规则文本在 dsh-plugin-spec。无构建步骤，权限仅声明 filesystem:read，不调用模型、不发网络请求。0.4.0 起移除旧 CLI 与构建技能，0.3.x 已标记 deprecated。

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

- ENTRY/FLOW/BOOST 三层问题地图（识别安装启动 / 装配用升级卸载 / Cordis 实践）
- 以 SKILL.md 注册按需加载的 agent 技能，不占常驻上下文
- 证据规则：static ≠ runtime、not-run ≠ pass，PASS 需命令/产物/环境/日期
- 检查路由：一致性检查交 dsh-standards，规则文本查 dsh-plugin-spec

## 适用场景

- 开发 DSH 插件前按三层问题自查结构
- 让 agent 用技能审查插件并区分已跑/未跑结论
- 查阅宿主版本差异与插件扩展形态的组合问题

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L9: DSH 插件的指南层——解释要检查什么、为什么重要、判定归谁；自身不做认证、不打分、不排名，只把检查路由到 `dsh-standards`。
> L33: `dsh-plugin-guide` 是 DSH 插件的**指南层**：它解释要检查什么、为什么重要，以及判定应该由哪个工具负责。安装后它向宿主注册一个按需加载的 agent 技能，技能正文就是 `SKILL.md`，其中的相对引
> L219: |模型|不调用模型：技能文本由宿主注入上下文，无额外模型能力要求|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-plugin-guide 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-10", "2026-12-20"]
    y-axis "stars" 69 --> 76
    line [70, 71, 72, 73, 74, 75, 75]
```

2026-11-21 70 → 2026-12-20 75（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ab8277cfe71b` · [字段定义](../../DATASET.md)*
