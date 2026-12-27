# PerryLink/dsh-plugin-guide

⭐ 77 · JavaScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/PerryLink/dsh-plugin-guide) · [官网](https://www.npmjs.com/package/dsh-plugin-guide) · 个人维护 · 中文 README

**DSH 插件质量的社区指南与按需 Agent 技能**

面向 DeepSeek Harness（DSH）插件作者的社区指南层与按需加载的 Agent 技能，系统梳理 ENTRY（识别与启动）、FLOW（用户旅程）、BOOST（Cordis 最佳实践）三层问题地图、宿主版本差异与证据纪律（pass 须带命令/产物/环境/日期），并将实际一致性检查路由到 dsh-standards 执行。自身仅做文字指南与路由，不做认证、打分或排名，声明能力仅限包内文件读取。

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

- ENTRY/FLOW/BOOST 三层质量问题地图与证据纪律
- 按需加载技能（index.js 注册 SKILL.md），不占用常驻系统提示词
- 零构建、零运行时依赖，仅声明 fs:read 权限
- 与 dsh-standards/dsh-plugin-spec/dsh-plugin-start 的生态分工

## 适用场景

- 为 DSH 插件开发前先弄清 ENTRY/FLOW/BOOST 该查什么
- 在对话中点名该技能审阅目标插件并得到分层结论
- 插件发布前按 docs/release-checklist.md 自查

## 场景标签

`代码审查` `教程课程` · 领域:编码与开发

## 证据(README 行号)

> L15: `dsh-plugin-guide` 是 DeepSeek Harness 插件与扩展质量的社区指南层及按需 Agent 技能：系统梳理 `ENTRY`（识别与启动）、`FLOW`（安装/配置/使用/升级/卸载用户旅程）与 `BO
> L44: - **按需加载技能**：通过 `index.js` 读取 `SKILL.md` 并以目录型 `resourceBase` 注册 `dsh-plugin-guide` 技能，不占用常驻系统提示词。
> L67: - **声明能力**：仅 `fs:read`（读取包内 `SKILL.md` 与 `docs/`）；零网络请求、零外部命令执行。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-plugin-guide 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-10", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 72 --> 78
    line [73, 74, 75, 76, 77, 77]
```

2026-11-28 73 → 2026-12-27 77（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3e8dd881e460` · [字段定义](../../DATASET.md)*
