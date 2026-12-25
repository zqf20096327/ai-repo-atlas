# appleweiping/MOIRAI

⭐ 132 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/appleweiping/MOIRAI) · 个人维护 · 中文 README

**长篇小说多智能体生成引擎：维护世界状态与视角一致性**

将长篇小说生成组织为四阶段运行时：Mnemosyne 账本以 append-only 事件流与 SHA-256 Merkle 链维护世界状态，Lachesis 规划器生成 3 条候选情节分支并打分，Clotho 负责英/中双语文本合成并检测陈词滥调，Atropos 门在提交前做视角泄漏与连续性审计并提供修订 diff。提供 Web Editorial Studio、CLI 与 stdio MCP 接口，仓库内含 benchmark 套件与论文稿件。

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

- append-only WorldEvent 事件流与 Merkle 哈希链，支持任意章节边界的状态回放
- 四态认知信念矩阵（unknown/suspected/witnessed/misbelieved）实现 POV 视角隔离
- 反事实多分支情节推演与确定性 canon 预检
- 提交前混合确定性+语义审核门，保留修订前后 diff

## 适用场景

- 生成多章节长篇小说并追踪人物状态与伏笔
- 写第三人称限知视角的悬疑/推理故事并防止视角泄漏
- 对生成的章节做连续性与一致性审计
- 英中双语长篇故事实验与评测基准运行

## 场景标签

`多智能体` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L7: Named after the **Moirai** of Greek mythology — **Clotho** (who spins the thread), **Lachesis** (who measures the al
> L47: - **Choreographed Third-Limited Prose Synthesis**: Translates the winning `PlotBranch` scene beats, tactile sensory
> L65: |**Delivery Surfaces**|CLI or notebook script|TUI + headless CLI|Studio + CLI + Agent skill|Desktop/Web Markdown ID

## 星数曲线

```mermaid
xychart-beta
    title "appleweiping/MOIRAI 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-23", "2026-12-25"]
    y-axis "stars" 130 --> 133
    line [131, 132, 132]
```

2026-12-07 131 → 2026-12-25 132（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `3b975670b332` · [字段定义](../../DATASET.md)*
