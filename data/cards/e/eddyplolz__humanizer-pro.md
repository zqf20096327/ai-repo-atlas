# eddyplolz/humanizer-pro

⭐ 3 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/eddyplolz/humanizer-pro) · [官网](https://pypi.org/project/humanizer-pro/) · 个人维护

**给写作者与编辑检测并改写 AI 痕迹文本的本地工具**

由两部分组成：一个可装入 Claude Code、Codex 等编码 agent 的 skill，用于解释 AI 写作习惯并按要求改写；一个本地命令行检查器 humanizer-audit，逐行给出风险评分与触发词，不改写文件。提供 compare 模式核对改写保留了数字、日期、姓名、链接等事实，支持 wikitext 的 wiki 模式、SARIF 输出、pre-commit 钩子与 GitHub Action。全程本地运行，无需账号、API key 或联网；README 声明其对短文本（<150 词）评分弱，且不声称能用作 AI 检测器。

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

- 命令行检查器逐行输出风险评分、触发词与原因，支持 --json/--sarif 输出
- compare 模式核对改写保留数字、日期、姓名、链接、引用与代码样本
- 提供 Claude Code 插件、npx skills、git clone 三种安装方式及 pre-commit/GitHub Action 集成
- 本地运行无网络连接，README 明确声明不作为 AI 检测器使用

## 适用场景

- 发布前清理 AI 起草的文档并核对事实未被改掉
- 在 CI 中对 PR 的 Markdown 文本做写作检查
- 维基编辑按 wiki 模式去除宣传语气并保留引用
- 编辑团队批量审计文档中的机器写作习惯

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: **Finds the habits that make text read as machine-written, removes them, and checks that every fact survived.** Runs
> L179: The checker reads text files and lists each problem with its line number and the words that triggered it. It never
> L211: - use `--compare original.md revised.md` to check that a rewrite kept the numbers, dates, names of 2 or more words

## 星数曲线

```mermaid
xychart-beta
    title "eddyplolz/humanizer-pro 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-16"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-16 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `58069c3ba401` · [字段定义](../../DATASET.md)*
