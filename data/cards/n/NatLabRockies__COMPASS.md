# NatLabRockies/COMPASS

⭐ 18 · Python · BSD-3-Clause · 推送 2026-12-30 · [GitHub](https://github.com/NatLabRockies/COMPASS) · [官网](https://natlabrockies.github.io/COMPASS/) · 组织维护

**面向能源基础设施开发的法规条例自动提取与编目工具**

COMPASS 利用 LLM 自动化收集并维护能源基础设施相关的州级与地方性法规、条例清单。流程分两步：为每个辖区检索相应条例文档，再从文档中抽取结构化数据存入带版本管理的数据库，可导出为 CSV、Excel 或 GeoPackage 供下游查询。内置幻觉防护（清洗文本与原文比对，偏离过大即丢弃）、来源 URL 可追溯，以及 LLM 调用前的低成本启发式过滤来控制成本。由 National Laboratories of the Rockies 维护，每年运行管线并将数据集发布至 OpenEI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检索条例文档并抽取结构化数据，导出 CSV/Excel/GeoPackage
- 幻觉防护：清洗文本与原文比对，偏离即丢弃
- 每条记录携带原文档 URL，可审计核查
- LLM 调用前用启发式过滤剔除无关文本以控制成本

## 适用场景

- 查询某辖区能源基础设施 setbacks、高度限制、噪声阈值等数值
- 为选址与容量建模工具（如 reV）提供结构化条例数据
- 接入 GIS 工作流使用条例数据
- 获取 NLR 每年发布的 OpenEI 更新数据集

## 场景标签

`文档解析` `数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L30: is an innovative software tool that harnesses the power of Large Language
> L34: At a high level, COMPASS does two things: it *retrieves* the right ordinance

## 星数曲线

```mermaid
xychart-beta
    title "NatLabRockies/COMPASS 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 16 --> 19
    line [17, 18, 17, 18, 18]
```

2026-12-04 17 → 2027-01-02 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `18a7e8357ada` · [字段定义](../../DATASET.md)*
