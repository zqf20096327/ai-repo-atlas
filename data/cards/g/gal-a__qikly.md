# gal-a/qikly

⭐ 48 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/gal-a/qikly) · [官网](https://www.qikly.com/) · 个人维护

**为开发者做变异测试并从隐藏验收标准生成测试的工具**

qikly 的核心 --score 命令做变异测试：向代码副本植入小型缺陷，运行既有测试统计 caught/missed，将漏检缺陷转化为待补测试的问题，无需模型与 key，可跑在每次 PR 上；提供 --changed-since、--max-missed、--score-seed、--json 等用于 CI 的旗标与退出码约定。另含 Independent SDD 流程：从验收标准生成测试，而编码 agent 看不到这些标准；--propose-unit-tests 用自有 key 调模型。以 pip/uv 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 变异测试：在代码副本植入缺陷，统计测试是否将其杀死，原文件不被改动
- --score 无模型无 key，可在每个 pull request 上运行
- 独立 SDD：测试由编码 agent 看不到的验收标准生成
- CI 支持：--changed-since、--max-missed、JSON 报告与定义的退出码

## 适用场景

- 在 PR 上检查通过中的测试能否察觉植入的缺陷
- 让编码 agent 写代码、由其看不到的验收标准生成测试套件
- 用 --scaffold 把漏检缺陷转成待补测试的任务清单

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L8: **qikly plants small faults in your code and shows which ones your tests miss.**
> L43: |**In CI**|🔁 An inspection on every change to the house|No model and no key, so it can run on every pull request; s
> L63: |**Next**|🛠️ Add detectors where it stayed quiet|`--scaffold` writes a task file from the questions, `--tasks` writ

## 星数曲线

```mermaid
xychart-beta
    title "gal-a/qikly 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 35 --> 49
    line [36, 37, 38, 41, 42, 43, 44, 45, 46, 48, 48]
```

2026-12-04 36 → 2027-01-02 48（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `9a4af253f9df` · [字段定义](../../DATASET.md)*
