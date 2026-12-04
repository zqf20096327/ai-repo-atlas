# sukamenev/booktrans

⭐ 59 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/sukamenev/booktrans) · 个人维护

**整本书 AI 翻译流水线：侦察、翻译、编辑、脚注一次完成**

面向整本书翻译的命令行流水线：输入 epub/fb2/html/pdf/md/txt，输出 epub、fb2、html、md、txt、LaTeX 或 pdf。流程包括标记检测与样式普查、预扫描叙述者与术语、分块共享上下文翻译、脱离原文的编辑与对照校验、脚注保留、断点续跑与费用报告。默认通过 Claude Code 等 agent CLI 驱动模型，也支持 API 与自定义 CLI；用户自行选择模型与翻译规则。需 Python 3.9+ 与已配置的模型后端；DRM 加密 EPUB 被拒。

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

- 共享术语与滚动情节摘要的分块翻译，编辑后对照原文校验
- 断点续跑：中断后重跑同一命令继续，重建输出不再调用模型
- 保留诗歌、图片、链接、表格与脚注位置，翻译代码注释不译代码
- 自动检测源语言；目标语言规则文件可自行扩展

## 适用场景

- 把整本外文小说一次运行翻译成目标语言并输出 epub
- 为语言学习者生成段落对照的双语电子书
- 系列书籍沿用前册的人名与术语译法
- 用 --only qa 在正式翻译前快速检查排版解析质量

## 场景标签

 · 领域:翻译/出版工具

## 证据(README 行号)

> L5: **Translate a whole book in one run.** Takes epub, fb2, html, pdf, md or txt;
> L23: book-level workflow, whether you use Antigravity, Claude Code, Codex or an API.
> L38: The pipeline detects markup, scouts the book, translates, edits, verifies and

## 星数曲线

```mermaid
xychart-beta
    title "sukamenev/booktrans 星数(近 9 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04"]
    y-axis "stars" 52 --> 60
    line [53, 54, 53, 55, 56, 57, 58, 59, 59]
```

2026-11-01 53 → 2026-12-04 59（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `ccada65a2d31` · [字段定义](../../DATASET.md)*
