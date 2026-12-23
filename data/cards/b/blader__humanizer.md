# blader/humanizer

⭐ 83,539 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/blader/humanizer) · [官网](https://skills.sh/blader/humanizer) · 个人维护

**给 AI agent 用的改写技能：把 AI 腔英文改得像人写的**

以 SKILL.md 形式分发的 agent 技能，读取用户草稿后按 26 种写作模式（源自 Wikipedia 的 AI 写作特征清单）重写英文散文，删除套话、夸饰与机器人式句式，保留事实细节；支持提供个人写作样本以匹配个人文风。可通过 npx skills 命令安装到 Claude Code、Codex、Cursor 等多种 agent，也可复制 SKILL.md 或在网页聊天中直接粘贴使用。README 声明其目标非绕过 AI 检测器，且可能在草稿外补充事实。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.5 天,年发版 6,22 位贡献者
- 涨星:近 1 天 **+400**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800

## 能力要点

- 基于 26 种 AI 写作特征模式（据 Wikipedia Signs of AI writing）进行改写
- 支持粘贴个人写作样本匹配个人文风
- 改写前读全文、改写后校验引语/数字/结论不变
- 可安装到 Claude Code、Codex、Cursor、Gemini CLI 等多种 agent

## 适用场景

- 把 AI 生成的邮件、公告改写成自然的人类行文
- 让 Claude Code / Cursor 直接改写文档中的英文散文
- 用个人写作样本让通知类消息保持自己的语气

## 场景标签

`提示工程` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L3: An agent skill that rewrites AI-sounding English prose so it reads like you wrote it.
> L46: Humanizer checks 26 writing patterns drawn from Wikipedia's Signs of AI writing and edits to real drafts.
> L82: In clients that support skill shortcuts, you can also run `/humanizer`. On files, Humanizer reads the whole file fi

## 星数曲线

```mermaid
xychart-beta
    title "blader/humanizer 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 71156 --> 84664
    line [72281, 72749, 73568, 73967, 74319, 74621, 74981, 75510, 76116, 76604, 77056, 77338, 77683, 78088, 78898, 79309, 79671, 80007, 80405, 80930, 81208, 81791, 82121, 82458, 82801, 83242, 83539]
```

2026-11-24 72,281 → 2026-12-23 83,539（+11,258）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d80b429f95c1` · [字段定义](../../DATASET.md)*
