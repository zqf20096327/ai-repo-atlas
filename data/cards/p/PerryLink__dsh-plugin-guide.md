# PerryLink/dsh-plugin-guide

⭐ 78 · JavaScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-plugin-guide) · [官网](https://www.npmjs.com/package/dsh-plugin-guide) · 组织维护 · 中文 README

**DSH 插件质量的社区指南与按需 Agent 技能**

dsh-plugin-guide 是 DeepSeek Harness（DSH）插件与扩展质量的社区指南层，以按需加载的 Agent 技能形式提供：梳理 ENTRY（识别与启动）、FLOW（安装/配置/使用/升级/卸载用户旅程）、BOOST（Cordis 最佳实践）三层问题地图、宿主版本差异与证据纪律，实际一致性检查路由至 dsh-standards 执行。仅声明 fs:read 权限，零网络请求、零外部命令执行，无编译步骤，不占常驻系统提示词。面向 DSH 插件作者，README 明确其非官方认证或排名。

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

- ENTRY/FLOW/BOOST 三层质量地图与证据纪律（not-run ≠ pass）
- 按需加载的 Agent 技能，读取 SKILL.md 注册，不占常驻上下文
- 实际检查路由至 dsh-standards，本包负责指南与分工
- 仅 fs:read 权限，零网络请求与命令执行，无构建步骤

## 适用场景

- 为 DSH 插件发布前自查 ENTRY/FLOW/BOOST 各层问题
- 在对话中让 Agent 按需调取插件质量指南并路由到检查工具
- 查阅插件宿主版本差异与发布自查清单

## 场景标签

 · 领域:开发者工具/插件生态指南

## 证据(README 行号)

> L19: `dsh-plugin-guide` 是 DeepSeek Harness 插件与扩展质量的社区指南层及按需 Agent 技能：系统梳理 `ENTRY`（识别与启动）、`FLOW`（安装/配置/使用/升级/卸载用户旅程）与 `BO
> L52: - **按需加载技能**：通过 `index.js` 读取 `SKILL.md` 并以目录型 `resourceBase` 注册 `dsh-plugin-guide` 技能，不占用常驻系统提示词。
> L76: - **非官方认证或排名**：本包是社区指南与检查路由层，不颁发认证、不打分、不排名；当前 API 签名与细节以 DSH 自带 `dsh-doc` 为准。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-plugin-guide 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-25", "2026-12-26", "2026-12-28", "2027-01-02"]
    y-axis "stars" 73 --> 79
    line [74, 75, 76, 77, 78, 78]
```

2026-12-03 74 → 2027-01-02 78（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9b31cb5cf314` · [字段定义](../../DATASET.md)*
