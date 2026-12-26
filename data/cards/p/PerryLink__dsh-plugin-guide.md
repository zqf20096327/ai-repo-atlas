# PerryLink/dsh-plugin-guide

⭐ 77 · JavaScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/PerryLink/dsh-plugin-guide) · [官网](https://www.npmjs.com/package/dsh-plugin-guide) · 组织维护 · 中文 README

**DSH 插件质量的社区指南与 Agent 技能：ENTRY/FLOW/BOOST 三层问题地图**

面向 DeepSeek Harness（DSH）插件作者的社区指南层，以按需加载的 Agent 技能形式提供：系统梳理 ENTRY（识别与启动）、FLOW（安装/配置/使用/升级/卸载旅程）与 BOOST（Cordis 最佳实践）三层问题地图、宿主版本差异与证据纪律（如 not-run 不得写作 pass），并将实际一致性检查路由至 dsh-standards 执行。仅声明 fs:read 权限，零网络请求、零外部命令执行、零运行时依赖，不颁发认证、不打分、不排名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ENTRY/FLOW/BOOST 三层质量地图与证据纪律（每条 pass 须带命令、产物、环境与日期）
- 按需加载技能：读取 SKILL.md 以目录型 resourceBase 注册，不占用常驻系统提示词
- 零构建直出：无编译步骤，卸载即通过 Cordis effect 彻底撤回注册
- 仅声明 fs:read 权限：零网络请求、零外部命令执行

## 适用场景

- 开发 DSH 插件前先理清 ENTRY/FLOW/BOOST 三层该问的问题
- 在对话中让 Agent 按技能审阅目标插件的合规性并区分 not-run 层
- 插件发布前按 docs/release-checklist.md 自查清单逐项核对

## 场景标签

`代码审查` `教程课程` · 领域:编码与开发

## 证据(README 行号)

> L15: `dsh-plugin-guide` 是 DeepSeek Harness 插件与扩展质量的社区指南层及按需 Agent 技能：系统梳理 `ENTRY`（识别与启动）、`FLOW`（安装/配置/使用/升级/卸载用户旅程）与 `BO
> L41: - **按需加载技能**：通过 `index.js` 读取 `SKILL.md` 并以目录型 `resourceBase` 注册 `dsh-plugin-guide` 技能，不占用常驻系统提示词。
> L54: |`dsh-plugin-guide`|Agent 技能|按需加载的质量地图、宿主版本差异与检查路由技能|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-plugin-guide 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-10", "2026-12-25", "2026-12-26"]
    y-axis "stars" 72 --> 78
    line [73, 74, 75, 76, 77]
```

2026-11-27 73 → 2026-12-26 77（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `b252e01e4aeb` · [字段定义](../../DATASET.md)*
