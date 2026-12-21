# skymanbp/CodeEraser

⭐ 18 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/skymanbp/CodeEraser) · [官网](https://codeeraser.dev) · 个人维护 · 中文 README

**为 AI 辅助编码仓库在写入时拦截重复与膨胀代码的工具**

面向 LLM 辅助开发场景的代码质量防护工具：以写入时守卫（write-time guard）在代码落盘前拒绝重复克隆与超过行数预算的写入，并提供残留检测、死代码判定、文档重复、churn 与 0–1000 分数的棘轮门禁。判定引擎用 Rust 度量、Haskell 判分，全程确定性、无模型参与。支持 12 种语言的语法级判定。以 CLI、GUI、Claude Code 插件（5 hooks、21 个只读 MCP 工具）、pre-commit 与 CI 形式提供；安装物未签名，需用 SHA256SUMS 校验。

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

- 写入时守卫在落盘前拒绝重复克隆并指名重复区域
- 判定全程确定性：no model anywhere，文本仅经本地 ce → ce-core 管道
- 以 CLI、GUI、Claude Code 插件、pre-commit、CI 五种形态提供同一能力
- 支持 12 种语言语法判定与 5 词 shingle/Jaccard 文档重复检测

## 适用场景

- 防止 AI 编码代理在仓库中重复粘贴已有函数
- 对文件行数设置硬预算并逐步拆分超限文件
- 在 CI 中拒绝引入重复块或残留的合并
- 清除擦除后留下的注释掉/被覆盖等死代码残留

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L11: LLM-assisted codebases drift the same way: the same function written twice, the same paragraph pasted into three fi
> L72: - **Deterministic:** no model anywhere; text crosses only the local `ce` → `ce-core` pipe, and the core opens no fi
> L20: **Runs as** CLI · GUI ( eleven screens) · Claude Code plugin ( five hooks, one skill, one command, twenty-one read-

## 星数曲线

```mermaid
xychart-beta
    title "skymanbp/CodeEraser 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-12", "2026-12-18", "2026-12-21"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-11-22 15 → 2026-12-21 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b3ac8113c72c` · [字段定义](../../DATASET.md)*
