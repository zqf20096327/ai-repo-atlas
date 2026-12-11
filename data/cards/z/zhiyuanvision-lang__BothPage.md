# zhiyuanvision-lang/BothPage

⭐ 5 · JavaScript · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/zhiyuanvision-lang/BothPage) · [官网](https://zhiyuanv.com/bothpage.html) · 组织维护 · 中文 README

**开发者与 ML 研究者的本地 Markdown+Git 笔记，与 AI agent 共同维护**

BothPage 是一个本地优先的 Markdown + Git 笔记库（~/Bothpage），供开发者、ML 研究者与其编码 agent（Claude Code/Cursor/Codex 等）共同维护。核心机制：零归档采集（自然语言输入自动路由到项目笔记）、离线 BM25+多语言向量混合检索实现语义召回、

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个 MCP 工具：journal_append/note_search/recall/doc_check 等
- 离线 BM25 + 多语言向量混合语义检索，无需联网
- 30 秒金字塔约定：1 行结论 + ≤5 条要点，AI 生成内容自动精简
- 修改人类撰写的段落需用户一键批准

## 适用场景

- 在 IDE 会话开始时自动召回既往架构决策与超参结论，避免重复失败实验
- 记录实验日志、loss 异常观察与论文技巧
- 用 doc_check 保持代码仓库内 docs/ 文档可扫读

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Built for developers and ML researchers — let you and your AI agents maintain the same notes.
> L20: 1. **IDE-Native Co-Maintenance vs. Browser Silos (Zero Copy-Paste, No Repeated Dead Ends)**: Cloud docs lock contex
> L80: - **100% Local-First**: Plain Markdown + Git on your machine. No cloud lock-in; even if you never buy, reading and 

## 星数曲线

```mermaid
xychart-beta
    title "zhiyuanvision-lang/BothPage 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-11"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-05 4 → 2026-12-11 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `fd04b199dd08` · [字段定义](../../DATASET.md)*
