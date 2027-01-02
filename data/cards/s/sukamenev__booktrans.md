# sukamenev/booktrans

⭐ 66 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/sukamenev/booktrans) · 个人维护 · 中文 README

**整本书 AI 翻译流水线：探测、翻译、编辑、脚注一次完成**

命令行整本书翻译流水线：输入 epub、fb2、pdf、html、md、txt，输出 epub、fb2、html、md、txt、LaTeX 或 pdf。流程包括检测出版商标记并扫描叙述者、人名、术语，随后分块翻译并共享术语表与滚动情节摘要，再进行编辑、对照校验、添加脚注与格式构建；支持中断后续跑、无模型调用的格式重建、系列书人名一致性继承与双语对照输出。面向需要把整本书交给 LLM 翻译的个人译者与读者；拒绝 DRM 加密 EPUB，声明不替代人工译者。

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

- 分块翻译共享术语与滚动情节摘要，跨章保持人名术语一致
- 中断续跑与无需模型调用的输出格式重建
- 首轮做样式普查，由模型判定标记角色并写入可手编的 structure.json
- 多 agent 后端：Claude Code/Antigravity/Codex/OpenCode 或 API

## 适用场景

- 一次跑完整本小说的翻译并得到可发布格式的电子书
- 制作原译对照的双语书供语言学习
- 系列书翻译时继承先前人名与译法
- 翻译前用 --only qa 快速检查版式解析是否正确

## 场景标签

 · 领域:机器翻译/电子书工具

## 证据(README 行号)

> L5: **Translate a whole book in one run.** Takes epub, fb2, html, pdf, md or txt;
> L39: The pipeline detects markup, scouts the book, translates, edits, verifies and
> L42: **Claude Code is the default agent.** Shell wrappers select ready-made profiles:

## 星数曲线

```mermaid
xychart-beta
    title "sukamenev/booktrans 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-27", "2027-01-02"]
    y-axis "stars" 58 --> 67
    line [59, 60, 61, 62, 63, 64, 66, 66]
```

2026-12-04 59 → 2027-01-02 66（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `dffba891ca24` · [字段定义](../../DATASET.md)*
