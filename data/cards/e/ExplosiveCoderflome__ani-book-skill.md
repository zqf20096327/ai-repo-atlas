# ExplosiveCoderflome/ani-book-skill

⭐ 138 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/ExplosiveCoderflome/ani-book-skill) · [官网](https://github.com/ExplosiveCoderflome/ani-book-skill/releases/latest) · 个人维护 · 中文 README

**面向 AI 助手的中英文长篇小说创作 Agent Skill**

以 Agent Skill 形式提供的中英文长篇小说工作流：把选题、拆书、规划、逐章正文、修订、审校与连续性维护组织为可恢复流程，产物为本地 Markdown/YAML 工作区。AI 助手负责创作与审校，Python 脚本负责状态校验、检索与导出（TXT/EPUB）。需 Python 3.10+ 与 PyYAML 6.x，可安装到 Codex、Gemini CLI、Claude Code 等支持 Agent Skills 的客户端；无命令执行能力时无法核验状态或导出。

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

- 可恢复的长篇工作流：状态、恢复记录与检查点，中断后按已验收章节续写
- 拆书流程保留阅读范围、证据台账与来源锚点，结论可追溯
- 连续性维护：事实、伏笔、角色知情边界与关系约束台账
- 支持从同一验收版本导出 TXT 与 EPUB

## 适用场景

- 接手写到一半的旧稿，恢复进度继续连载
- 从一句设定逐步推进到全书完本并导出
- 拆解参考作品并迁移其机制到原创小说
- 检查长篇剧情矛盾并按编号采纳修订

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L15: Ani Book Skill 是面向中英文长篇小说的 **通用 Agent Skill**。它把选题、拆书、规划、正文、修订和连续性维护组织成可恢复的工作流，产物保存在你能直接阅读、编辑和备份的本地 Markdown / YAML
> L17: **AI 助手负责理解与创作，Skill 规定流程，本地工具核对状态、版本和依赖。** 你可以逐项决定关键设置，也可以把指定范围交给 AI 助手推进。原稿保持不变，剧情判断能追到章节和原文位置。
> L229: 只想试写时，可以让能读取文件的助手打开 SKILL.md 并按需读取参考文档。管理长篇工作区需要文件读写、**Python 3.10+ 与 PyYAML 6.x**。没有命令执行能力时可预览或另存候选稿，不能核验状态或导出已验收

## 星数曲线

```mermaid
xychart-beta
    title "ExplosiveCoderflome/ani-book-skill 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 124 --> 139
    line [125, 126, 127, 128, 130, 131, 135, 137, 138]
```

2026-12-04 125 → 2026-12-23 138（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `973a4d531887` · [字段定义](../../DATASET.md)*
