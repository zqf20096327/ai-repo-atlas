# ExplosiveCoderflome/ani-book-skill

⭐ 135 · Python · Apache-2.0 · 推送 2026-11-20 · [GitHub](https://github.com/ExplosiveCoderflome/ani-book-skill) · [官网](https://www.agensi.io/skills/produce-long-form-novel-one-sentence-to-a-chinese-novel) · 个人维护 · 中文 README

**面向中文长篇小说作者的 Codex 写作 Skill**

Ani Book Skill 是一个安装到 Codex 的创作流程 Skill：把开书选题、拆书分析、全书与卷规划、逐章写作、修订审校、连续性维护和 TXT 导出组织成可恢复的工作流，产物保存为本地 Markdown/YAML 文件。Codex 负责理解与生成，Python 脚本（novelctl.py）负责状态校验、检索与导出。要求 Codex、Git 与 Python 3.10+；去 AI 化修订绑定具体证据，检测器分数不作为唯一验收标准。作者以 Apache 2.0 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 $produce-long-form-novel 命令贯通开书、拆书、规划、写作到导出 TXT 的完整流程
- 拆书流程保留来源快照、证据台账与覆盖地图，支持原创机制迁移与同人创作
- 写法合同与去 AI 化修订：初稿应用、受约束二稿、同合同审校、定点修文
- novel-state.yaml 等工件支持中断恢复、连续性提交与稳定章节导出

## 适用场景

- 从一句设定出发逐章写完一部长篇中文小说
- 拆解有权使用的参考文本并迁移其写法机制到原创作品
- 长篇连载中管理伏笔、人物关系与中断恢复
- 对章节做反模板化修订以减少 AI 味

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L15: Ani Book Skill 是面向中文长篇小说的 **Codex 原生 Skill**。它把选题、拆书、规划、正文、修订和连续性维护组织成可恢复的工作流，产物保存在你能直接阅读、编辑和备份的本地 Markdown / YAML 
> L17: **Codex 负责理解与创作，Skill 规定流程，本地工具核对状态、版本和依赖。** 你可以逐项决定关键设置，也可以把指定范围交给 Codex 推进。
> L238: Codex 本身是唯一的创作理解、规划、生成、审校与判断引擎，Python 处理状态校验、检索与导出。小说和拆书资料可以直接在本地工作区阅读和编辑。本项目吸收了 AI-Novel-Writing-Assistant 的长篇生产经

## 星数曲线

```mermaid
xychart-beta
    title "ExplosiveCoderflome/ani-book-skill 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19"]
    y-axis "stars" 124 --> 136
    line [125, 126, 127, 128, 130, 131, 135, 135]
```

2026-12-04 125 → 2026-12-19 135（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0258edc1c2f7` · [字段定义](../../DATASET.md)*
