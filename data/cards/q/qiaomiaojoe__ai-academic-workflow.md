# qiaomiaojoe/ai-academic-workflow

⭐ 15 · JavaScript · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/qiaomiaojoe/ai-academic-workflow) · 个人维护 · 中文 README

**面向学术作者的 Claude Code/Codex skills 库，覆盖论文写作全流程**

「AI学术训练营」配套的 48 个 skills 集合，按期刊初稿、综述文章、投稿与审稿三条工作流组织，覆盖选题、文献检索与验真、研究设计、数据分析、写作、投稿与返修各阶段。每个 skill 由方法依据、可执行指令与人工确认节点三层构成，设置不编造文献、验真零容忍等硬约束，checkpoint 必停等作者拍板。通过脚本或 git clone 安装到 Claude Code / Codex 的 skills 目录；检索、PDF 获取、Zotero 等依赖外部工具，缺失时按降级路径运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 48 个 skills 按三条工作流组织，可整段运行也可独立运行单步
- 每个 skill 含硬约束：不编造文献、验真零容忍、每个数值报 N
- 投稿与审稿流程保留作者批准记录，返修按轮次落盘不覆盖
- 定量 7 + 定性 11 共 18 个 prompt 可脱离 skills 直接复制使用

## 适用场景

- 从选题到全文初稿跑完一篇研究性论文流程
- 做系统/叙事/整合式综述的检索、筛选与证据综合
- 收到审稿意见后拆分意见、写逐条回复与返修稿
- 用 lit-verify 核查参考文献是否真实存在

## 场景标签

`科研工具` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: > 「**AI学术训练营**」（乔淼PhD）配套的 **AI学术工作流** skills 库，按 **期刊初稿**、**综述文章**、**投稿与审稿** 三条工作流组织，共 **48 个 skills**。先选要完成的工作流，再按阶
> L20: - 🤖 **Skill** — 把方法步骤翻译成 Claude Code / Codex 能执行的指令，硬约束写死（不编造文献、验真零容忍、零结果合法呈现、每个数值报 N）

## 星数曲线

```mermaid
xychart-beta
    title "qiaomiaojoe/ai-academic-workflow 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-18", "2026-12-28", "2026-12-29"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-11-30 13 → 2026-12-29 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b81bdf4deee5` · [字段定义](../../DATASET.md)*
