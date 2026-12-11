# mrmps/classifier-dev

⭐ 442 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/mrmps/classifier-dev) · [官网](https://classifier.dev) · 个人维护

**给开发者的零样本文本分类 HTTP API，无需注册密钥**

一个通过普通 HTTP 提供零样本文本分类的服务与配套工具：输入纯文本和候选标签，返回标签与校准置信度，单次最多 1,000 条文本。实现为单个 Cloudflare Worker，无数据库无框架，主模型为 TypeSafe 的 Jev 决策模型（非语言模型），LLM 链作为不可用时的回退并标记 FALLBACK。附 npm 分发的 CLI（classify 命令）与 MCP 服务器；匿名可用，付费工作区密钥解锁 smart 层的推理模型升级。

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

- 纯 HTTP 调用，无需 API key 或注册，单请求最多 1,000 条文本
- Jev 决策模型输出校准置信度，约 150ms 返回
- 付费层对低置信度单标签结果用推理模型重问并标记 escalated
- 长文本自动分块（Chonkie RecursiveChunker）后并行筛选再汇总

## 适用场景

- 给文本打垃圾/类别标签而不想注册任何账号
- 批量对新闻标题、反馈内容做分类并拿到置信度
- 通过 CLI 对文件内容做分类（如 bug/feature/praise）

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: Zero-shot text classification. Plain text in, a label and a calibrated
> L13: Single Cloudflare Worker. No database, no framework, no build step beyond esbuild.
> L129: Both tiers answer from TypeSafe's Jev, a decision

## 星数曲线

```mermaid
xychart-beta
    title "mrmps/classifier-dev 星数(近 10 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-25", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 436 --> 443
    line [437, 438, 439, 440, 441, 442, 440, 441, 442, 442]
```

2026-11-12 437 → 2026-12-11 442（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5718cb0f24fa` · [字段定义](../../DATASET.md)*
