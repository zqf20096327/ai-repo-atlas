# Ikalus1988/MisakaNet

⭐ 549 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Ikalus1988/MisakaNet) · [官网](https://misakanet.org) · 个人维护

**为编码 agent 提供失败教训检索的 MCP 服务器**

面向 AI 编码 agent 的 D1 备份失败记忆库：把已验证的错误修复经验存为带证据分级（E0–E4）的 Markdown 教训，agent 出错时通过 MCP 工具或 HTTP 端点检索教训而非重新猜测；无命中时返回 no_match 并生成 intake 表单供提交新教训。检索以纯标准库 BM25 为主，托管端点在未命中时提供可关闭的 bge-m3 语义回退；本地路径提供 SQLite FTS5 增量缓存与 hook 模式。通过 PyPI/npm 安装器或各 MCP 客户端插件接入，读取匿名无需账号。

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

- 1.5k+ 条经审核的失败教训，按证据分级 E0–E4（E4 需两个不同客户端实际复用）
- 纯 Python 标准库 BM25 检索，无需向量库；托管端点可选 bge-m3 语义回退
- 以 MCP 服务器（托管 7 工具 + 本地 stdio 10 工具）、llms.txt 与插件形式分发
- 本地 SQLite FTS5 缓存支持低延迟查询与中文 CJK bigram

## 适用场景

- 让编码 agent 检索已有的数据库锁死、编码错误等修复方案
- 把团队踩过的坑沉淀为可检索、带出处的教训库
- 为语料库提交新失败报告并追踪其审核进度

## 场景标签

`Agent 记忆` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L88: MisakaNet is a D1-backed failure memory for AI coding agents. When an error shows up, the agent
> L96: |**Lessons**|failure-recovery knowledge base; D1 is the sole corpus source, with public revisions and audit history
> L103: |❌ an agent runtime|✅ a searchable lesson database|

## 星数曲线

```mermaid
xychart-beta
    title "Ikalus1988/MisakaNet 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-28", "2027-01-02"]
    y-axis "stars" 544 --> 572
    line [568, 569, 570, 546, 547, 548, 547, 548, 549, 549]
```

2026-12-04 568 → 2027-01-02 549（-19）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a497434d8921` · [字段定义](../../DATASET.md)*
