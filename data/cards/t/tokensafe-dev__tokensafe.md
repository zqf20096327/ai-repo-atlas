# tokensafe-dev/tokensafe

⭐ 49 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/tokensafe-dev/tokensafe) · [官网](https://tokensafe.dev) · 组织维护

**为 AI 编码 agent 提供上下文裁剪、运行时验证与风险分级审查的基础设施**

TokenSafe 是面向 AI 编码 agent 的本地基础设施平台，包含三个共享同一本地引擎与 SQLite 存储的能力：Context 通过 AST 切片、范围限定搜索与输出压缩减少 agent 读取的内容；Sextant 实现名为 OUMV（观察/理解/变更/验证）的协议，通过 18 个适配器接入 React、Next.js、FastAPI、Flask、Django、Gin、Express、Spring Boot 等运行中的应用；Review Gatekeeper 按工程风险将 diff 分为 Tier 0/1/2，仅将高风险变更路由给人工审查。通过 MCP 工具、CLI、hooks、代理层等形式接入既有 agent。部分功能（OUMV 写路径、Review Gatekeeper）需付费计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AST 感知代码切片与 BM25 排序的仓库搜索（Tree-sitter 覆盖 13 种语言）
- OUMV 运行时协议：观察、理解、变更、验证运行中的应用
- 18 个认证适配器覆盖 React/Vue/Angular/Next.js/FastAPI/Flask/Django/Gin/Express 等
- 确定性风险路由：Tier 0 自动合并、Tier 1 快审、Tier 2 深审，带哈希链审计记录

## 适用场景

- 减少 AI agent 的上下文消耗与 token 开销
- 让 agent 在编辑代码后对运行中的应用做真实验证
- 团队按风险分级自动化 PR 审查流程

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7:  TokenSafe is an integrated infrastructure platform for AI coding agents. Context cuts what your agent reads. Sextan
> L85: Sextant is the OUMV runtime shipped with TokenSafe. **OUMV** is the protocol — **Observe, Understand, Mutate, Verif
> L107: Without a live runtime, `oumv` degrades deliberately: `status` reports `DISCONNECTED`, `observe`/`understand` answ

## 星数曲线

```mermaid
xychart-beta
    title "tokensafe-dev/tokensafe 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 46 --> 50
    line [47, 48, 47, 48, 49, 49]
```

2026-11-25 47 → 2026-12-24 49（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e266ed3414cd` · [字段定义](../../DATASET.md)*
