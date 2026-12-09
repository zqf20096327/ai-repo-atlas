# appleweiping/MOIRAI

⭐ 131 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/appleweiping/MOIRAI) · 个人维护 · 中文 README

**面向创作者的多 Agent 长篇小说生成引擎与编辑工作台**

将多章节小说生成建模为带状态、可审计的叙事编译流程：以 append-only WorldEvent 流维护世界状态，用四态认知信念矩阵切分每个角色可知的事实以避免全知视角泄漏，通过反事实多分支情节推演选纲，并在提交前运行确定性+语义混合的连续性审查门。提供双语 Editorial Web Studio（FastAPI）、统一 CLI 与零依赖 stdio MCP 三种使用面。README 未给出依赖安装细节（安装命令位于窗口外行）。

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

- append-only 事件溯源 + SHA-256 Merkle 链的章节状态审计
- 四态认知信念矩阵实现 POV 安全的秘密掩蔽与反讽（misbelieved）
- K=3 反事实情节分支推演与确定性 canon 预检
- 提供 Web Studio、CLI、MCP 三种交付面

## 适用场景

- 生成长篇连载小说并追踪角色/物品/地点的连续性
- 写作第三人称限知视角的悬疑/推理情节时防止角色知晓未见证的秘密
- 管理伏笔（Chekhov hook）的埋设与兑现窗口
- 通过 Merkle 链审计章节文本是否被静默篡改

## 场景标签

`多智能体` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L7: Named after the **Moirai** of Greek mythology — **Clotho** (who spins the thread), **Lachesis** (who measures the al
> L9: While single-pass novel scripts and flat RAG pipelines can draft plausible isolated scenes, multi-chapter generation
> L65: |**Delivery Surfaces**|CLI or notebook script|TUI + headless CLI|Studio + CLI + Agent skill|Desktop/Web Markdown ID

## 星数曲线

```mermaid
xychart-beta
    title "appleweiping/MOIRAI 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-09"]
    y-axis "stars" 130 --> 132
    line [131, 131]
```

2026-12-07 131 → 2026-12-09 131（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `bca3115e80b9` · [字段定义](../../DATASET.md)*
