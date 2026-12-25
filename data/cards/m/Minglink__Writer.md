# Minglink/Writer

⭐ 28 · TypeScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/Minglink/Writer) · [官网](https://github.com/Minglink/Writer/releases/latest) · 个人维护 · 中文 README

**面向网文长篇作者的本地优先 AI 写作 Agent 工作台**

基于 Electron 的桌面端与 Android 原生端写作应用，通过 WebDAV（含坚果云）实现双端同步。核心机制包括：800+ 章动态 Lorebook 记忆召回与按时间线裁剪的防剧透引擎、所有 AI 修改须经红绿 Diff 提案审阅后才落盘、6 角色多智能体编剧室、四大工坊（仿写/查重/脑洞/人物）、76+ 开源技能市场，以及 9 大 AI 订阅账号直连。作品以 UTF-8 Markdown 本地存储；采用 PolyForm Noncommercial 协议，禁止商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 800+ 章动态 Lorebook 实体召回与限知防剧透时间线裁剪
- AI 修改一律先出红绿 Diff 提案、作者确认后原子写入
- 9 大 AI 订阅平台账号直连与多账号主备自动切号
- Windows 与 Android 通过 WebDAV 字节级同步与冲突副本保护

## 适用场景

- 连载百万字网文时检索伏笔、人设与设定防吃书
- 回改前文章节时避免 AI 泄露后续剧情底牌
- 电脑写稿、手机通勤续写并双端同步
- 对 AI 改稿逐行审阅后决定是否接受

## 场景标签

`AI 写作` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L35: 它不是那种输一句话吐三千字行活的“代笔玩具”，而是一套**把项目目录、八百章高速记忆账本、76+ 开源专家技能市场、四大灵感与仿写工坊、6 角色编剧室、主流 AI 订阅账号直连，以及 Windows 桌面端 ↔ Android 手
> L84: - **覆盖 9 大主流 AI 订阅平台**：`Google Antigravity`（内置客户端开箱即登 + 多节点自动降级）、`Google Gemini CLI`、`OpenAI Codex (ChatGPT)`、`GitH
> L117: - **红绿 Diff 审阅确认落盘**：智能体对任何文稿、大纲、设定的修改一律先生成红绿增删对照提案，经作者确认后由 Core 进程带乐观版本锁原子写入。

## 星数曲线

```mermaid
xychart-beta
    title "Minglink/Writer 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 4 --> 30
    line [6, 8, 9, 10, 13, 17, 19, 20, 21, 25, 27, 28]
```

2026-12-02 6 → 2026-12-25 28（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `eefea44c4bf6` · [字段定义](../../DATASET.md)*
