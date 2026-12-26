# appleweiping/EURYNOME

⭐ 130 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/appleweiping/EURYNOME) · 个人维护

**面向仓库级编码 agent 的反过拟合程序修复运行时**

EURYNOME 是一个面向自主软件工程的运行时与反事实程序修复引擎，目标是无公开单元测试之外的补丁过拟合问题。它由三个模块组成：SCG 构建.zero-LLM-token 的仓库依赖图并用 BM25+PPR 定位故障切片；CDTO 在未打补丁的工作区上认证差分测试与 CoT-执行分歧审计；DUCS 在隔离的 side-git 分支上以 Dirichlet 策略分配多分支编辑预算。提供终端 demo、Web DAG 检查器与 REPL 命令，通过 OpenAI 兼容 API 接入模型。需 Node.js ≥ 22.18 与 Git。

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

- SCG 零 token 仓库依赖图定位与故障切片排序（BM25 + Stack Anchor + PageRank）
- CDTO 在未打补丁仓库上认证差分测试见证与边界探测
- DUCS 在 side-git 隔离分支上进行 K=3 反事实快照搜索与停机认证
- 自带离线终端 demo 与浏览器 DAG/切片可视化检查器

## 适用场景

- 在仓库级编码任务中生成并验证补丁后做反过拟合审计
- 用差分测试见证检查补丁是否仅靠字面绕过公开测试
- 可视化多分支修复过程与 KV 缓存/分歧指标

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L13: **EURYNOME** is an execution-grounded, uncertainty-regulated autonomous software engineering runtime and counterfac
> L25: ### 1. `SCG` — Symbolic-Causal Localization & Fault-Slice Grounding (`src/scg/`)
> L44: EURYNOME ships with both an offline deterministic **Terminal Counterfactual Repair Demo** and an interactive browse

## 星数曲线

```mermaid
xychart-beta
    title "appleweiping/EURYNOME 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-24", "2026-12-26"]
    y-axis "stars" 129 --> 132
    line [131, 130, 130]
```

2026-12-09 131 → 2026-12-26 130（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d81ca1783cc0` · [字段定义](../../DATASET.md)*
