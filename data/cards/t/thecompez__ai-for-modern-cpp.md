# thecompez/ai-for-modern-cpp

⭐ 32 · CMake · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/thecompez/ai-for-modern-cpp) · 个人维护

**供 AI 编码 agent 使用的现代 C++ 工程规范知识库**

以 Markdown 工程契约形式组织的知识仓库，供可读取仓库文件的编码 agent 使用；内容含政策规则（docs/policy/）、任务路由指南、正误模式示例、必须可构建的 C++26 参考代码和验证 agent 行为的 evals。使用方式是将本仓库与产品仓库一并交给 agent，通过 AGENTS.md 路由加载适用政策，并按 FAST/NORMAL/HIGH/ULTRA 四档执行强度限定探索预算与验证上限。README 明确说明它不是模型、运行时或编译器，不自动保证软件正确。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五类知识：规则、任务路由、模式示例、可构建 C++26 参考、evals
- FAST/NORMAL/HIGH/ULTRA 四档执行强度与探索预算上限
- 安全契约覆盖未定义行为预防（SAFE-014–SAFE-020）与性能工程政策（PERF-001–PERF-040）
- 跨会话 execute/resume 检查点与可选 ORC 编排策略

## 适用场景

- 让编码 agent 按统一工程规范开发或迁移 C++20/23/26 项目
- 对已发布产品或维护分支以 NORMAL 强度做受限维护
- 对发布资格或深度审计以 HIGH/ULTRA 强度执行验证与评审

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L7: Use it with an agent that can read repository files; it is not a model,
> L113: This repository combines five forms of knowledge:
> L115: 1. **Rules** — stable, enforceable policy in `docs/policy/`, routed by `AGENTS.md`.

## 星数曲线

```mermaid
xychart-beta
    title "thecompez/ai-for-modern-cpp 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-30", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-21"]
    y-axis "stars" 26 --> 33
    line [27, 28, 29, 30, 31, 32, 32]
```

2026-11-22 27 → 2026-12-21 32（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3ea37496f14d` · [字段定义](../../DATASET.md)*
