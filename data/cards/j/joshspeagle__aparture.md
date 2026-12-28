# joshspeagle/aparture

⭐ 20 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/joshspeagle/aparture) · [官网](https://joshspeagle.com/aparture/) · 个人维护

**面向科研人员：按个人研究方向筛选 arXiv 论文并生成每日简报**

Aparture 让用户用几段文字描述自己的研究，每次运行对所在 arXiv 分类中的新论文逐篇评分，精读高分论文后生成一页简报；用户可在页面上标记/跳过论文并添加笔记，这些反馈连同历史运行保存为纯文本文件，作为下次运行的上下文。提供两种形态：可嵌入 Claude Code/Codex/Cursor 等已有 AI 产品的 Agent Skills 技能包（无需 API key），以及本地浏览器运行的 Next.js 应用，每步可选不同模型，并支持播客文本生成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按用户研究画像对每日新 arXiv 论文评分并生成一页简报
- 用户反馈（星标/跳过/笔记）以纯文本文件持久化并影响后续运行
- 双形态分发：开放 Agent Skills 格式技能包 + 本地 Next.js 网页应用
- 应用内每步可指定模型，支持 Anthropic/Google/OpenAI/OpenRouter/xAI 或本地模型

## 适用场景

- 每天自动收到与自己研究方向相关的论文简报
- 在 Cursor/Claude Code 等工具里直接请求 my arXiv briefing
- 定时跑命令行任务生成简报供团队阅读
- 把精选论文转成播客文本收听

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: Aparture uses your memory of your own research and reading to find the day's most relevant arXiv papers and write a 
> L11: You describe your work in a few paragraphs. Each run grades every new paper in your arXiv categories against that t
> L30: The skill is a folder of instructions and scripts in the open Agent Skills format. It runs inside an AI product tha
> L41: The app runs in your browser, on your own computer. You choose a model for each step, from Anthropic, Google, OpenA

## 星数曲线

```mermaid
xychart-beta
    title "joshspeagle/aparture 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-29 20 → 2026-12-28 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `ed74c63582e6` · [字段定义](../../DATASET.md)*
