# Ikalus1988/MisakaNet

⭐ 548 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Ikalus1988/MisakaNet) · [官网](https://misakanet.org) · 个人维护 · 中文 README

**给编码 agent 用的故障记忆 MCP 服务器：查已验证修复**

面向 AI 编码 agent 的 git 托管故障记忆库与 MCP 服务器：错误发生时 agent 检索仓库中由证据分级（E0–E4）、如同代码般评审的 Markdown 课程文件，直接套用他人已验证的修复；无命中则返回 no_match 并生成 intake 表单供报告新故障。检索默认基于 Python 标准库 BM25，托管端点在无匹配时提供可关闭的语义回退（bge-m3）。提供托管 MCP 端点（8 工具）与本地 stdio 服务器（11 工具）、npm 安装器、GitHub Action（CI 中对失败工作流检索并评论最接近课程）、以及可下载引用的语料与基准产物包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8+11 个 MCP 工具，托管端点匿名读取无需账号或 token
- 课程按证据分级 E0–E4，E4 需两个以上不同客户端实际检索
- 本地路径提供 SQLite FTS5 增量索引缓存与 hook 模式 JSON 输出
- GitHub Action 在工作流失败时检索课程并评论到 PR

## 适用场景

- agent 遇到 database is locked 等错误时检索已验证修复而非猜测
- 把 CI 工作流失败自动匹配到历史课程并评论在 PR 上
- 把无人见过的错误通过 intake 上报给语料库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L47: MisakaNet is a git-backed failure memory for AI coding agents. When an error shows up, the agent
> L64: |❌ a general memory system|✅ a failure-recovery knowledge layer|
> L65: |❌ an agent runtime|✅ a searchable lesson database|

## 星数曲线

```mermaid
xychart-beta
    title "Ikalus1988/MisakaNet 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-23"]
    y-axis "stars" 544 --> 572
    line [567, 568, 569, 570, 546, 547, 548, 548]
```

2026-11-28 567 → 2026-12-23 548（-19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7c43433ea96a` · [字段定义](../../DATASET.md)*
