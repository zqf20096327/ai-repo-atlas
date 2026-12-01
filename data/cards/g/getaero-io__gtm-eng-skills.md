# getaero-io/gtm-eng-skills

⭐ 90 · TypeScript · MIT · 推送 2026-11-23 · [GitHub](https://github.com/getaero-io/gtm-eng-skills) · [官网](https://code.deepline.com) · 组织维护

**为 Claude Code 提供 10 个 GTM 销售/拓客 agent 技能集**

面向 GTM（市场进入）工程师的 Claude Code 技能集合，每个技能为 SKILL.md 格式的 markdown 文件，编码数据供应商调用顺序（瀑布式）、结果验证、成本控制与输出格式。底层通过 Deepline CLI 编排 40+ 数据供应商（Apollo、PDL、Hunter 等），覆盖线索富化、TAM 构建、信号发现、LinkedIn URL 解析、投递自动化等场景。另提供可部署的云工作流 JSON 与实验性草稿技能，支持任何兼容 SKILL.md 格式的编码 agent。使用需注册 Deepline 账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个 SKILL.md 格式技能，覆盖 TAM 构建、信号发现、线索富化等 GTM 工作流
- 底层 Deepline CLI 编排 40+ 数据供应商，内置成本感知路由与瀑布式回退
- 提供 3 个可部署的云工作流（入站资格判定、Slack 按钮监听）
- 兼容 Claude Code/Cursor/Codex CLI 等支持 SKILL.md 格式的 agent

## 适用场景

- 按 ICP 筛选条件批量构建目标市场客户名单
- 为 CSV 联系人批量解析并验证 LinkedIn URL
- 分析赢单/输单客户差异信号并建立打分模型
- 把 Clay 表格配置迁移为本地可运行的富化脚本

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L39: Each skill is a markdown file (`SKILL.md`) that encodes:
> L45: Skills use the Deepline CLI under the hood — one command that orchestrates 40+ data providers (Apollo, Crustdata, P
> L193: These skills work with any AI coding agent that supports the `SKILL.md` format:

## 星数曲线

```mermaid
xychart-beta
    title "getaero-io/gtm-eng-skills 星数(近 14 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-01"]
    y-axis "stars" 68 --> 92
    line [71, 72, 70, 74, 75, 76, 79, 81, 83, 85, 86, 87, 90, 90]
```

2026-10-29 71 → 2026-12-01 90（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `2df2e2066daf` · [字段定义](../../DATASET.md)*
