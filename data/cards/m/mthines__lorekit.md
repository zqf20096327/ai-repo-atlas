# mthines/lorekit

⭐ 26 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mthines/lorekit) · [官网](https://lorekit.io) · 个人维护

**为 AI 编码 agent 提供持久记忆库：记录并复用踩坑经验**

面向编码 agent 的持久记忆工具：agent 在会话中遇到错误并解决后，通过 lifecycle hooks 写下经验教训（markdown 文件），后续会话或他人机器上遇到同类错误时按工具名与错误文本匹配注入最多三条教训。教训按 branch/repo/project/global 作用域组织，按重复次数排序并基于实际使用率归档。支持本地离线（无账号）与托管/自托管（Supabase+Vercel）两种模式，通过 MCP 接入 Claude Code、Cursor、Codex 等客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 错误匹配 recall：工具调用失败时注入匹配教训（Claude Code）
- 教训按作用域存储，markdown 格式可 grep/diff/提交
- 按实际打开率统计做晋升与归档的保留策略
- 提供 dashboard、CLI（search/dedupe/lint 等）与自托管部署指南

## 适用场景

- 让团队多个 agent 共享同一套踩坑经验
- 减少 agent 在同类错误上重复试错
- 把反复出现的问题沉淀为 CLAUDE.md 规则前的验证阶段

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L22: Works with **Claude Code** and **Cursor**, Codex (experimental), and any MCP
> L87: The installer wires the MCP server, three companion skills, and the lifecycle
> L179: All integrations share one zero-dependency hook engine; each host only gets a

## 星数曲线

```mermaid
xychart-beta
    title "mthines/lorekit 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-10", "2027-01-02"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-12-04 25 → 2027-01-02 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c3cf9bba7228` · [字段定义](../../DATASET.md)*
