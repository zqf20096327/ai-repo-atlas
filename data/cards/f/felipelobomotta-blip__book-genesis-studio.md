# felipelobomotta-blip/book-genesis-studio

⭐ 194 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/felipelobomotta-blip/book-genesis-studio) · [官网](https://felipelobomotta-blip.github.io/book-genesis-studio/) · 个人维护

**本地图书写作工作室：把一句话点子经 8 阶段流程写成 EPUB**

一个纯 Python 标准库实现的本地编辑工作室，通过浏览器 UI（127.0.0.1:4173）运行 8 阶段写作流程：点子催化、人物构建、章节大纲、草稿、对抗审计、受限 A/B 修订、评分与 EPUB 导出。AI 生成依赖用户已登录的 Codex 或 Claude Code CLI，消耗其账户配额；也可作为插件安装到 16 个 agent 目标。支持 EN/PT-BR 界面，章节以 Markdown 文件保存在本地文件夹，支持暂停后从检查点恢复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 阶段编辑流水线：从一句话点子到 EPUB 与营销物料导出
- 盲审批评者隔离：4 类读者在隔离上下文中冷评，不见大纲与评分
- 确定性 Prose X-Ray 遥测：纯代码测量对话比例、句式节奏与 AI 痕迹
- 零外部依赖，纯 Python stdlib；700+ 自动化测试不调用模型

## 适用场景

- 独立作者用已有 AI CLI 账户写长篇小说并导出 EPUB
- 需要对章节大纲与人物设定做连贯性检查的写作项目
- 在浏览器编辑器中本地管理章节草稿、快照与版本恢复

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **Turn a one-line shower idea into an audited, EPUB-ready book — locally, on your own AI CLI.**
> L11: *Zero external dependencies · Pure Python stdlib · Runs on your existing Codex / Claude Code / agent CLI · MIT lice

## 星数曲线

```mermaid
xychart-beta
    title "felipelobomotta-blip/book-genesis-studio 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 174 --> 195
    line [175, 176, 177, 179, 180, 181, 183, 184, 188, 189, 190, 191, 193, 194, 194]
```

2026-12-04 175 → 2027-01-02 194（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e3ded9f9f51a` · [字段定义](../../DATASET.md)*
