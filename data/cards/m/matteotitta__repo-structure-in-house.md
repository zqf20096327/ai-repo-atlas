# matteotitta/repo-structure-in-house

⭐ 74 · MIT · 推送 2026-11-11 · [GitHub](https://github.com/matteotitta/repo-structure-in-house) · [官网](https://genesysgrowth.com) · 个人维护

**给 B2B 营销人员的 Claude Code 上下文目录模板**

一个仓库结构模板：通过 GitHub template fork/克隆后，用户在 context/ 文件夹填入公司信息（ICP、竞品、定位、语气、消息），Claude Code 写作前会先读取这些上下文，使产出内容保持一致的公司口吻。每个文件夹附一页 CLAUDE.md 说明用途，附带一个填好的虚构 B2B SaaS 示例（pulse-analytics）。研究/写作类 skills 本身不随仓库提供，随付费课程 Marketing Engineering University 提供；仓库 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 folder layout + 每个目录的 CLAUDE.md 说明
- 含一个完整填写的示例公司 pulse-analytics
- context/ 与 outputs/ 分离的结构约定，context 先读后写
- MIT 许可，通过 gh repo create --template 一键克隆

## 适用场景

- 让 Claude Code 生成营销文案前先加载公司上下文
- 为营销团队组织 ICP、竞品、定位、语气等资料
- 参考示例文件确定自己公司上下文文档的写法

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: The folder layout that gives Claude Code your company's context before it writes anything. Fork it, fill `context/` 
> L29: **The idea:** `context/` is written once and kept current. `outputs/` is where work happens. Because Claude reads `

## 星数曲线

```mermaid
xychart-beta
    title "matteotitta/repo-structure-in-house 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-21", "2026-11-25", "2026-11-29"]
    y-axis "stars" 67 --> 75
    line [69, 70, 68, 70, 71, 72, 73, 74, 74]
```

2026-10-27 69 → 2026-11-29 74（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `785ad243be42` · [字段定义](../../DATASET.md)*
