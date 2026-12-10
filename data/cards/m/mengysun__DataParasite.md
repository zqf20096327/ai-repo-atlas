# mengysun/DataParasite

⭐ 101 · JavaScript · BSD-3-Clause · 推送 2026-10-23 · [GitHub](https://github.com/mengysun/DataParasite) · 个人维护

**基于 coding agent 的可扩展在线数据采集框架**

DataParasite 面向需要为长实体列表采集结构化数据的研究者：以 CSV 实体清单为输入，通过单个 Python 脚本按实体并行发起 agentic 网络搜索，任务结构由 YAML 配置文件定义（schema、prompt、输出列），输出 JSONL（含 token 用量、耗时、成本估算）并自动生成清洗后的 CSV。主要用法是把任务交给 coding agent（Cursor-agent CLI、Codex CLI），也可脱离 agent 手动运行脚本；支持无输入文件的在线实体列表自采集。限制为结果中引用 URL 可能指向搜索起始页或失效。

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

- 实体采集按实体并行化，将长程任务转为可扩展并行流程
- 复用现成 coding agent 作编排器，无需自建多 agent 框架
- YAML 配置文件同时充当可复现的任务文档
- JSONL 记录含 token 用量、耗时与成本估算，便于审计

## 适用场景

- 为上百名学者批量采集学术履历等结构化信息
- 结合 coding agent 的联网能力从公开网页自建实体清单再抽取数据
- 计算社会科学研究中的数据整理与采集
- 复用任务模板文件夹适配新的采集问题

## 场景标签

`网页抓取` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L5: DataParasite is a simple yet versatile context engineered for scalable online data collection with LLMs. The project
> L10: Traditional deep research tools excel at individual deep-dive inquiries but struggle with structured data collectio

## 星数曲线

```mermaid
xychart-beta
    title "mengysun/DataParasite 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-11-30", "2026-12-10"]
    y-axis "stars" 100 --> 103
    line [102, 101, 101]
```

2026-11-11 102 → 2026-12-10 101（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `a1f9a6f4ebbd` · [字段定义](../../DATASET.md)*
