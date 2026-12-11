# mayank-urnextdoor/slop-score

⭐ 3 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/mayank-urnextdoor/slop-score) · 个人维护

**检测文本中 AI 风格措辞并可解释打分的 lint 工具**

读取 Markdown 或纯文本文件，按公式化程度打 0-100 分，指出扣分的具体词句并给出修改建议。核心基于正则表达式与统计规则，确定性、离线、无网络调用；分数可回溯到各检测器，每个发现带字符区间与建议。提供 Python 库、CLI、pre-commit 钩子与 CI 检查，可用 TOML 配置权重、阈值与词表，并支持第三方检测器扩展。可选 --rewrite 项调用 Claude 生成改写稿用于对比；当前为 alpha 状态，仅可从 GitHub 安装，尚不在 PyPI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 9 类检测器：套话、框架句、LLM 词汇、过渡词、Markdown 格式、hedging、em-dash、句长波动、三段式列表
- noisy-OR 计分公式，每分可回溯到具体检测器与字符区间
- 确定性离线核心，同一输入得分一致，无遥测
- 可选 Claude 改写功能，无 API key 时静默降级

## 适用场景

- 在 CI 中检查文档与 README 的 AI 风格措辞是否超标
- 用 pre-commit 钩子拦截模型草稿式文案提交
- 作为 Python 库批量分析文档集合并自定义检测器

## 场景标签

 · 领域:开发者工具/文本检查

## 证据(README 行号)

> L8: A style linter for prose. It reads a Markdown or text file, scores from 0 to 100 how formulaic
> L40: - Deterministic and offline. The core uses regular expressions and simple statistics. No model,
> L144: `--rewrite` sends the text and the list of findings to Claude and prints a revised version,

## 星数曲线

```mermaid
xychart-beta
    title "mayank-urnextdoor/slop-score 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `fb75a9f37b91` · [字段定义](../../DATASET.md)*
