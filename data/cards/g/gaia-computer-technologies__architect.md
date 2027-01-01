# gaia-computer-technologies/architect

⭐ 15 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/gaia-computer-technologies/architect) · [官网](https://skills.sh/gaia-computer-technologies/architect) · 组织维护

**为建筑师提供 45 个 Agent Skills 覆盖设计到施工全流程**

面向建筑师的 45 个开源 Agent Skills 集合，覆盖任务书、场地研究、DXF 图纸与图表、Rhino/Revit/IFC 连接器、规格说明、造价与碳排、RFI、场地报告、投标与收费等建筑实践环节。核心机制是约束模型输出：每个数字标注其依据、不编造引用、不做出合规裁定、连接器默认只读并在写入前提供 dry run。通过 Claude Code 插件或 npx skills 安装，支持约 70 个 agent，并附 evals 测试套件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 45 个技能、12 个经测试的脚本、8 个工具连接器、支持 70+ agent
- 每个数字标注依据，输出带验证免责声明，不做出合规裁定
- 通过 MCP 连接 Rhino/Revit/Archicad/IFC 等 BIM 与 CAD 软件
- 附 evals 测试套件：脚本在 CI 上验证，LLM eval 本地运行

## 适用场景

- 把会议记录整理成会议纪要和行动清单
- 从 OpenStreetMap 生成场地图底图和体量研究
- 核对图纸集与图纸台账的一致性
- 起草 RFI 日志和异议回复信函

## 场景标签

`AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L30: Architect is a set of 45 Agent Skills for the work architects actually do in a week: briefs and site reads, plannin
> L9: **45** skills · **12** tested scripts · **2** agents · **8** tool connectors · **70+** agents supported · **MIT**

## 星数曲线

```mermaid
xychart-beta
    title "gaia-computer-technologies/architect 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-01"]
    y-axis "stars" 9 --> 16
    line [10, 12, 13, 15, 15]
```

2026-12-19 10 → 2027-01-01 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `eb3523806073` · [字段定义](../../DATASET.md)*
