# vibeeval/deslop

⭐ 16 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/vibeeval/deslop) · 个人维护

**给 AI 生成文本做两遍改写的 agent 技能，5 个 Python 校验把关**

以 agent skill 形式分发：第一遍诊断、第二遍改写，任何一道门未过则自动重试（最多 3 次）。5 个仅依赖 Python 3 标准库的确定性校验脚本分别负责锁定事实（数字/日期/引语/URL）、扫描禁用模式、测量句长节奏、检测数字漂移与等长锁定、检查占位符与格式泄漏。默认阈值基于 101 篇真实土耳其语文本校准，支持其他语言一次性设置；声明不用于绕过 AI 检测器。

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

- 诊断→改写两遍流程 + 门未过自动重试（最多 3 次）
- 5 个零依赖 Python 校验门：事实锁定、禁用模式、节奏、漂移/等长、格式
- 阈值基于 71 篇真人文章与 30 篇 AI 文本实测校准，可自行重新校准
- 一次设置输出语言与预设格式，保存到 preferences.json

## 适用场景

- 把 AI 起草的文章改写成更自然的行文并保持事实不变
- 发布前对文本只做体检、不改写
- 保持字符长度基本不变的 UI 文案/字幕改写
- 编辑 Markdown 文档时保留代码块、表格与 frontmatter

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8: **deslop** is an open-source **AI text humanizer and anti-slop agent skill** that rewrites AI-sounding prose using a
> L10: > **Honest scope:** `deslop` edits for human readers and factual accuracy. It is **not** an AI-detector bypass tool

## 星数曲线

```mermaid
xychart-beta
    title "vibeeval/deslop 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-23", "2026-12-26"]
    y-axis "stars" 6 --> 17
    line [7, 13, 14, 15, 16, 16]
```

2026-12-13 7 → 2026-12-26 16（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `1cb6c9082ec2` · [字段定义](../../DATASET.md)*
