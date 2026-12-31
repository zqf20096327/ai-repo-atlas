# umstek/zero-shot-ie-bench

⭐ 10 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/umstek/zero-shot-ie-bench) · [官网](https://zsib.umstek.com) · 个人维护

**零样本信息抽取与分类基准：评测 88 个模型并公开榜单**

面向决策、分类、NER 与重排系统的零样本基准工程：目录以每系统一个 YAML 组织并做 schema 校验，测试集版本化且含金丝雀套件检测性能回退，运行记录只追加、结果表由脚本生成。覆盖 88 个系统/39 个家族，含 9 语言（无英语）多语言套件与成本、校准（Brier/ECE）度量。基准引擎用 TypeScript+Bun，本地 runner 为独立 Python/uv 项目经 HTTP 协议通信，另提供静态榜单与浏览器 BYOK 试玩界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 88 个系统 / 39 家族的零样本决策、分类、NER、重排评测
- append-only 运行历史，表格由 runs 生成，可检测性能漂移
- 9 语言（无英语）多语言套件与每题实测成本、Brier/ECE 校准表
- 提供线上榜单与浏览器 BYOK 试玩界面

## 适用场景

- 为业务选型决策/抽取模型查看准确率、延迟与成本对比
- 新增模型时按目录 schema 添加条目并跑 canary 检测
- 对比各模型在罕见文字/小语种上的零样本表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Zero-shot information-extraction and classification benchmark: a curated
> L17: - **Bench** (`bench/`): TypeScript + Bun — provider adapters (one per
> L22: - **Board / Playground** (`apps/`): static decision board and a

## 星数曲线

```mermaid
xychart-beta
    title "umstek/zero-shot-ie-bench 星数(近 3 点)"
    x-axis ["2026-10-31", "2026-12-07", "2026-12-31"]
    y-axis "stars" 6 --> 11
    line [7, 10, 10]
```

2026-10-31 7 → 2026-12-31 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `440cf391f461` · [字段定义](../../DATASET.md)*
