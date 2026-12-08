# intel/dokimi

⭐ 45 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/intel/dokimi) · 组织维护

**为技能/文档/仓库指引对编码 Agent 效果做 A/B 评测的工具**

Dokimi 通过成对开/关对照实验测量 agent 上下文内容的实际作用：同一评测集在有无某项变更（技能、MCP 文档、CLI、仓库指引）两种条件下运行，由同一评分器打分并给出带 p 值的差异。支持知识新颖性分析（区分技能教会模型什么与模型已知内容）、仓库扫描检测过期指引（扫描不调用模型）、技能精简候选的 token 节省对比，以及 CI 中拦截失效指引。目标用户为技能作者、仓库维护者、评测研究者与 CI 操作者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 成对开/关对照实验与同一评分器打分，输出带 p 值的差异
- 知识新颖性四分类：技能改进答案/模型已知/仍缺失/答案变差
- 仓库扫描检测过期与缺失指引，扫描不调用模型
- 支持 `--json --fail-on=fail` 将指引检查接入 CI 门禁

## 适用场景

- 验证技能、MCP 文档或仓库指引是否真正提升编码 agent 表现
- 扫描仓库中过期或未被 agent 加载的指引
- 自动生成更短的技能版本并对比 token 节省与知识保留
- 在 CI 中对失效的 agent 指引做门禁检查

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L7: Find out whether your agent's skills, documentation and repository instructions improve its work. Dokimi runs the sa
> L33: Skill author or reviewer · Repository maintainer · Evaluator or researcher · Agent / CI operator · Contributor
> L40: pip install dokimi

## 星数曲线

```mermaid
xychart-beta
    title "intel/dokimi 星数(近 14 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 7 --> 48
    line [10, 11, 12, 20, 29, 37, 38, 39, 40, 41, 42, 44, 45, 45]
```

2026-11-02 10 → 2026-12-08 45（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ecbdedc3f4d6` · [字段定义](../../DATASET.md)*
