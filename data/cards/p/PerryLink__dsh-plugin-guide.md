# PerryLink/dsh-plugin-guide

⭐ 75 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-plugin-guide) · [官网](https://www.npmjs.com/package/dsh-plugin-guide) · 组织维护 · 中文 README

**DSH 插件质量的社区指南与按需 Agent 技能**

面向 DeepSeek Harness 插件作者的指南层包：梳理 ENTRY（识别与启动）、FLOW（用户旅程）、BOOST（最佳实践）三层问题地图，含宿主版本差异与证据纪律文档；实际一致性检查路由至 dsh-standards。以按需加载的 SKILL.md 技能注册，不占常驻系统提示词，仅 fs:read 权限、零网络请求。声明非官方认证或排名，也不打分。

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

- ENTRY/FLOW/BOOST 三层质量地图与检查路由
- 按需加载 SKILL.md 技能，不占常驻系统提示词
- 仅 fs:read 权限，零网络请求、零外部命令执行
- 零构建直出，卸载经 Cordis effect 彻底撤回

## 适用场景

- 开发 DSH 插件前先问清三层质量要求
- 审阅目标插件的 ENTRY/FLOW/BOOST 完成情况
- 插件发布前按自查清单核对

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L15: `dsh-plugin-guide` 是 DeepSeek Harness 插件与扩展质量的社区指南层及按需 Agent 技能：系统梳理 `ENTRY`（识别与启动）、`FLOW`（安装/配置/使用/升级/卸载用户旅程）与 `BO
> L41: - **按需加载技能**：通过 `index.js` 读取 `SKILL.md` 并以目录型 `resourceBase` 注册 `dsh-plugin-guide` 技能，不占用常驻系统提示词。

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `30e09dabb19e` · [字段定义](../../DATASET.md)*
