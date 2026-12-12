# appleweiping/EURYNOME

⭐ 131 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/appleweiping/EURYNOME) · 个人维护

**仓库级自主编码 Agent 运行时：抑制过拟合补丁与线性轨迹崩塌**

面向仓库级编码 Agent 的自主软件工程运行时与反事实程序修复引擎，针对三类失败模式设计：弱测试通过的过拟合补丁、语言 CoT 与实际代码变更脱节、KV 前缀缓存失效与有效补丁被后续编辑破坏。核心机制由三个模块组成：SCG 构建零 LLM token 的仓库依赖图并用 BM25+锚点+PageRank 定位故障切片；CDTO 在未打补丁仓库上合成冻结的差分测试三重组并审计 CoT-执行分歧；DUCS 在隔离的 side-git 分支上做 Dirichlet 不确定性调控的反事实快照搜索。MIT 许可，需 Node.js ≥ 22.18 与 Git，README 附 2,860 次真实执行的基准评测。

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

- SCG 零 LLM token 仓库依赖图 + BM25/StackAnchor/PageRank 故障切片定位
- CDTO 在未打补丁仓库上合成差分验证测试并审计 CoT-执行分歧
- DUCS 在 namespace 隔离的 side-git 对象库中管理 3 个反事实分支，不改动目标仓库 .git
- REPL 提供 /patches、/apply、/undo、/fork 等补丁审查与快照回滚命令

## 适用场景

- 让自主编码 Agent 在仓库级任务上避免侥幸通过公开单元测试的过拟合补丁
- 在固定 token/调用预算下对比不同修复策略的解析率与回归率
- 通过 Web Inspector 可视化查看分支快照 DAG、PageRank 切片与分歧度量

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L13: **EURYNOME** is an execution-grounded, uncertainty-regulated autonomous software engineering runtime and counterfac
> L23: EURYNOME couples three synergistic static-and-dynamic verification modules inside a strict iso-budget loop (`src/sc
> L60: Requires **Node.js ≥ 22.18** and **Git**.

## 星数曲线

```mermaid
xychart-beta
    title "appleweiping/EURYNOME 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 130 --> 132
    line [131, 131]
```

2026-12-09 131 → 2026-12-12 131（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b4719b28e9b5` · [字段定义](../../DATASET.md)*
