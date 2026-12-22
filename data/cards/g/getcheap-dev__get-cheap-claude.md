# getcheap-dev/get-cheap-claude

⭐ 660 · Astro · MIT · 推送 2026-12-21 · [GitHub](https://github.com/getcheap-dev/get-cheap-claude) · [官网](https://getcheapclaude.dev/) · 组织维护 · 中文 README

**Claude API 中转站分组实测与报价对比站**

以榜单形式发布 Claude 各型号在中转站线路上的每日实测数据：可用率、稳定性、样本数、探针一致率、数据安全等级与每百万 Token 输入/输出报价，覆盖 6 个型号、15 家中转站，数据来自 Folkbench 公开快照（JSON，CC BY 4.0）。面向需要选用 Claude API 线路的用户，README 同时说明指标解读口径（如探针一致率不可推算换模比例），并披露原榜合作档位与外链返佣情况。仓库本身不含可安装运行的软件。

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

- 按型号给出 15 家中转站的可用率、稳定性与探针一致率实测表
- 每百万 Token 输入/输出报价，标注币种与 UTC 采样日期
- 数据安全等级依据运营主体、数据留存政策与核验材料
- 数据源为 Folkbench 公开 JSON 快照，CC BY 4.0 许可

## 适用场景

- 选 Claude API 中转线路前查看各站实测可用率与报价
- 对比两家中转站在同一型号分组上的探针表现
- 按数据安全等级筛选运营方披露更充分的线路

## 场景标签

 · 领域:LLM 基础设施/评测信息站

## 证据(README 行号)

> L1: # Get Cheap Claude · Claude 中转站测评与 API 线路对比
> L5: > 同一个 Claude 型号，两家中转站的表现差在哪里？在官网并排查看实测分组、可用率、数据安全等级、探针记录和 API 费用。
> L98: Folkbench · 下载当日公开快照（JSON） · CC BY 4.0

## 星数曲线

```mermaid
xychart-beta
    title "getcheap-dev/get-cheap-claude 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 302 --> 692
    line [334, 660]
```

2026-12-21 334 → 2026-12-22 660（+326）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ed8d6dea4495` · [字段定义](../../DATASET.md)*
