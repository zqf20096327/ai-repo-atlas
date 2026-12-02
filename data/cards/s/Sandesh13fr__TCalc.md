# Sandesh13fr/TCalc

⭐ 46 · TypeScript · MIT · 推送 2026-11-13 · [GitHub](https://github.com/Sandesh13fr/TCalc) · [官网](https://tcalc.younix.xyz/) · 个人维护

**为 coding agent 本地估算工作区 token 并推荐模型**

TCalc 扫描本地代码工作区，按文件、目录与语言估算 token，在预算内生成 repo map、目标感知的 agent 规则与报告，并针对实际上下文与任务目标给出最便宜够用、均衡、高置信三类模型推荐。全部计算本地运行，无遥测与源码上传；提供 local-first 与 cloud-ok 两种隐私模式控制推荐范围。以 CLI、VS Code 扩展、JetBrains 插件 MVP 及 stdio MCP 服务器形式提供，模型目录保持 provider 中立。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次扫描回答三个问题：上下文去向、哪个模型够用、agent 应先读什么
- 支持 local-first 隐私模式，无合格本地模型时明确报告而非回退云端
- 生成预算内 repo map、AGENTS.md/.cursorrules 等 agent 规则与 MCP 配置
- stdio MCP 服务器为实验性 MVP，仅支持 stdio 传输

## 适用场景

- 接入 coding agent 前评估工作区 token 规模与上下文预算
- 根据任务目标对比模型的上下文适配度与预估成本
- 为 Cursor、Claude Code 等工具生成仓库级 agent 规则与 MCP 配置

## 场景标签

 · 领域:开发者工具/LLM 辅助编程

## 证据(README 行号)

> L37: The scanner, recommender, report generator, and integrations share the same local-first core. Model catalogs stay p
> L106: TCalc can expose the same scan, recommendation, repo-map, rules, and report capabilities over stdio MCP. It also g

## 星数曲线

```mermaid
xychart-beta
    title "Sandesh13fr/TCalc 星数(近 11 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-15", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 29 --> 47
    line [30, 31, 34, 41, 30, 44, 45, 46, 45, 46, 46]
```

2026-10-30 30 → 2026-12-02 46（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `e479b8f12322` · [字段定义](../../DATASET.md)*
