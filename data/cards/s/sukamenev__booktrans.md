# sukamenev/booktrans

⭐ 64 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/sukamenev/booktrans) · 个人维护

**整本书翻译流水线 CLI： scout→翻译→编辑→校验一次完成**

命令行工具，读取 epub/fb2/html/pdf/md/txt，输出 epub/fb2/html/md/txt/LaTeX/pdf 成书。流水线检测出版商标记、scout 叙事者与专名、分块带共享术语与情节摘要翻译、无原文编辑、对照原文校验、添加脚注，可中断续跑，重构建不重复模型调用。用户可通过 agent CLI（Claude Code/Antigravity/Codex）或 API 接入模型并自行选择翻译规则；PDF 读取需可选 poppler 或内置 pypdfium2 提取。不支持 DRM 加密 EPUB。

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

- 整本书一次运行完成：scout、分块翻译、编辑、校验、构建输出
- 支持 Claude Code/Antigravity/Codex 等 agent CLI 及 API 后端，可按 pass 指定模型
- 中断可续跑，重构建不发起模型请求
- 保留脚注、链接、表格、诗歌，支持系列书一致性（--like）与双语版输出

## 适用场景

- 将整本小说翻译成目标语言并保留排版与脚注
- 为语言学习者生成双语对照书籍
- 系列书籍保持人名与术语一致翻译
- 先跑 QA 预检再决定是否长时间翻译

## 场景标签

 · 领域:机器翻译/电子书工具

## 证据(README 行号)

> L5: **Translate a whole book in one run.** Takes epub, fb2, html, pdf, md or txt;
> L23: book-level workflow, whether you use Antigravity, Claude Code, Codex or an API.
> L38: The pipeline detects markup, scouts the book, translates, edits, verifies and

## 星数曲线

```mermaid
xychart-beta
    title "sukamenev/booktrans 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 54 --> 65
    line [55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 64]
```

2026-11-25 55 → 2026-12-24 64（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `87e71eb45b84` · [字段定义](../../DATASET.md)*
