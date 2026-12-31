# blader/humanizer

⭐ 86,041 · MIT · 推送 2026-12-30 · [GitHub](https://github.com/blader/humanizer) · [官网](https://skills.sh/blader/humanizer) · 个人维护

**给 AI agent 用的技能：去除文本中的 AI 痕迹，改写得更像人写的**

以 agent skill 形式发布的文本改写工具：基于 Wikipedia「Signs of AI writing」的 26 种写作模式检查并改写英文草稿，删除套话、修整句式与格式习惯，并支持用用户自己的写作样本匹配个人文风。改写前读取全文，改写后核对引用、数字与结论保持不变。可通过 npx skills CLI、Claude Code 插件市场、Codex/Cursor 插件等多种方式安装，也可直接把 SKILL.md 提示词粘贴进聊天使用。注意：可能会添加草稿中不存在的事实，发布前需核对。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 1.5 天,年发版 6,22 位贡献者
- 涨星:近 1 天 **+400**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800

## 能力要点

- 基于 26 种 AI 写作模式（源自 Wikipedia Signs of AI writing）改写文本
- 支持粘贴个人写作样本匹配用户文风
- 改写后核对引用、数字、结论保持完整，代码/数据/元数据不动
- 支持 Claude Code、Codex、Cursor、Gemini CLI、Copilot 等多种 agent 安装

## 适用场景

- 发布前把 AI 生成的博客、发布说明改写成自然的人类文风
- 用个人写作样本把消息和邮件改成自己的语气
- 检查已有文本中的 AI 写作痕迹而不改写

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: An agent skill that rewrites AI-sounding English prose so it reads like you wrote it.
> L12: npx skills add blader/humanizer
> L46: Humanizer checks 26 writing patterns drawn from Wikipedia's Signs of AI writing and edits to real drafts.

## 星数曲线

```mermaid
xychart-beta
    title "blader/humanizer 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 74457 --> 87094
    line [75510, 76116, 76604, 77056, 77338, 77683, 78088, 78898, 79309, 79671, 80007, 80405, 80930, 81208, 81791, 82121, 82458, 82801, 83242, 83539, 83864, 84163, 84399, 84646, 84942, 85712, 86041]
```

2026-12-02 75,510 → 2026-12-31 86,041（+10,531）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `141a0a0aa041` · [字段定义](../../DATASET.md)*
