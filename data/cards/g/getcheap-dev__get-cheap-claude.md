# getcheap-dev/get-cheap-claude

⭐ 660 · Astro · MIT · 推送 2026-12-21 · [GitHub](https://github.com/getcheap-dev/get-cheap-claude) · [官网](https://getcheapclaude.dev/) · 个人维护 · 中文 README

**Claude 中转站实测对比站：可用率、探针一致率与报价并排查看**

一个面向 Claude API 用户的测评数据站点（配套仓库），每日归档多家中转站按型号分组的实测数据，指标包括可用率、稳定性、样本数、探针一致率、数据安全等级与每百万 Token 输入/输出报价。README 说明各指标口径并提示样本数、币种与重复计费等比较注意事项。数据来自 Folkbench 公开快照（CC BY 4.0），声明原榜可能含合作档位、部分外链含返佣。本体是数据发布站，README 未包含可运行的代码或安装方式。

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

- 每日归档 6 个型号 × 14 家中转站的实测分组数据
- 可用率、稳定性、探针一致率、数据安全等级与 Token 报价并列呈现
- 数据来自 Folkbench 公开 JSON 快照，CC BY 4.0 许可
- 与 Get Cheap AI、Get Cheap GPT 共用同一批实测数据

## 适用场景

- 在多家 Claude 中转站之间并排比较可用率与报价
- 查看某个 Claude 型号各分组探针一致率的每日走势
- 按数据安全等级筛选中转站

## 场景标签

 · 领域:LLM 服务测评/信息聚合

## 证据(README 行号)

> L1: # Get Cheap Claude · Claude 中转站测评与 API 线路对比
> L95: 数据来自 Folkbench。原榜可能含合作档位和运营加分，部分外链含返佣。
> L97: Folkbench · 下载当日公开快照（JSON） · CC BY 4.0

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5779f95c6898` · [字段定义](../../DATASET.md)*
