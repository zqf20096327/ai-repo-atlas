# Ikalus1988/MisakaNet

⭐ 567 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/Ikalus1988/MisakaNet) · [官网](https://misakanet.org) · 个人维护 · 中文 README

**给 AI 编码 agent 的失败记忆库：检索已验证的修复教训**

以 git 仓库形式维护的失败恢复知识库：每条教训是一个 Markdown 文件，按证据等级 E0–E4 分级、以代码审查流程收录、用 BM25（Python 标准库实现）检索；托管 MCP 端点在 BM25 无命中时提供可关闭的语义回退（bge-m3 + Vectorize）。通过 MCP server（8–11 个工具）、各 agent 宿主的插件、PyPI 库、GitHub Action 等渠道接入，读取匿名免注册，写入需注册；教训由社区贡献，README 要求执行检索到的命令前先审查并在沙箱中运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 教训按证据分级：E0 intake → E1 审查 → E2 复现 → E3 CI 验证 → E4 双客户端复用
- 本地检索为 stdlib BM25，无需向量数据库与服务器；托管端点语义回退可用 MISAKANET_SEMANTIC=0 关闭
- 无命中时返回 no_match 并附可直接调用的 intake 表单
- 语料可在 data.misakanet.org 下载，逐文件带 SHA-256 与许可声明

## 适用场景

- 编码 agent 遇到错误时先检索已验证的修复教训再尝试
- 把工作流失败自动匹配教训并评论到 PR（GitHub Action）
- 向语料提交语料库尚未覆盖的失败（intake）
- 下载带版本与校验的语料集做引用或研究

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: > MisakaNet is where that payment is kept: a git-backed **failure memory**. Every lesson is a Markdown
> L47: **Git-backed failure memory for AI coding agents.** An error shows up → the agent searches → it
> L64: |❌ a general memory system|✅ a failure-recovery knowledge layer|
> L65: |❌ an agent runtime|✅ a searchable lesson database|

## 星数曲线

```mermaid
xychart-beta
    title "Ikalus1988/MisakaNet 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-11-29"]
    y-axis "stars" 566 --> 568
    line [567, 567]
```

2026-11-28 567 → 2026-11-29 567（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `20b718409312` · [字段定义](../../DATASET.md)*
