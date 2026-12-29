# iLearn-Lab/NovelClaw

⭐ 384 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/iLearn-Lab/NovelClaw) · [官网](https://hitsz-ds.github.io/CoLong-Idea-Studio/) · 个人维护 · 中文 README

**面向长篇小说作者的章节化 AI 写作工作台**

基于 FastAPI 的长篇小说写作工作区，将长篇创作组织为持续会话、故事板、手稿视图、角色/世界观面板与可编辑记忆库，而非单次提示生成。写作过程通过 /console/chat 发起，运行状态（worker.log、progress.log、章节输出、下载工件）全程可检查，章节生成后可在手稿/故事板/记忆库页面继续修订与续写。需自行在 /console/models 配置至少一个模型 API key，无配置则聊天不可用。包含 Portal 入口层、MultiAgent 构思层与主工作区 NovelClaw，另提供 Captain 任务路由与 Codex CLI 启动选项。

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

- 会话式长篇写作：故事板、手稿、角色/世界观面板与可编辑记忆库
- 运行全程可检查：worker.log、progress.log、章节文件与下载工件
- Docker 一键部署或 Windows 本地脚本启动（Portal/MultiAgent/NovelClaw 三服务）
- Captain 控制面：Scout/Builder/Architect/Expert Codex 路由与 JSONL 证据台账

## 适用场景

- 按章节持续推进长篇或连载小说写作
- 需要跨章节保持世界观与角色一致性的写作项目
- 作者主导、AI 辅助的协作式草稿与修订流程
- 构建可检查、可审计的长篇生成系统实验

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L10:  ✨ A structured long-form fiction workspace centered on chapter drafting, inspectable runs, manuscript review, and 
> L52: - 🧠 memory-aware drafting with inspectable chapter output and reusable story state.
> L215:  Open `/console/chat`, choose a provider, and submit an initial premise, tone, cast, or writing task. NovelClaw wi

## 星数曲线

```mermaid
xychart-beta
    title "iLearn-Lab/NovelClaw 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-14", "2026-12-20", "2026-12-23", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 373 --> 385
    line [374, 375, 376, 377, 378, 379, 380, 381, 382, 384, 384]
```

2026-11-30 374 → 2026-12-29 384（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `889d44671c3b` · [字段定义](../../DATASET.md)*
