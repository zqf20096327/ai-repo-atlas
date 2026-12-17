# HeiGeAi/HeiGe-GEO-SEO

⭐ 118 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/HeiGeAi/HeiGe-GEO-SEO) · 个人维护 · 中文 README

**面向中国市场的 GEO+SEO 内容可被 AI 引用优化工具箱**

以 Python CLI 提供的生成式引擎优化（GEO）与 SEO 工具：对网页做 6 维 22 项可被引用度评分、七类根因诊断、生成 robots.txt/llms.txt/JSON-LD schema、输出可喂给任意 LLM 的改写指令包与作战手册、SOV 与竞品替换度量。方法来自 GEO(KDD 2024)/AutoGEO 论文与多个开源审计项目，重点覆盖豆包、千问等国内引擎的抓取与发布路径。零依赖、仅 Python 3，离线运行；关键词搜索量、反链等需外部数据的功能不在内置范围。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 维 22 项可被引用度评分与 diagnose 七根因诊断，可进 CI
- LLM 无关的改写指令编译器，按目标引擎分叉并带反 AI 味约束
- 国内引擎抓取路径：博查/搜狗/百度索引与生态占位逻辑、百度主动推送
- 单源转译为 Claude Code/Codex/OpenClaw/Hermes 四套 agent 技能包

## 适用场景

- 检查我的落地页为什么没被豆包/千问引用并按根因修复
- 一键生成 robots.txt、llms.txt 和 JSON-LD schema
- 针对目标 AI 引擎规划内容发布平台与信源策略
- 把 GEO 评分与审计接进团队的 CI 流程

## 场景标签

 · 领域:营销/内容优化

## 证据(README 行号)

> L10: > 中国市场优先的 GEO(生成式引擎优化)+ SEO 内容优化系统。让你的内容和网页被豆包、通义千问、DeepSeek、文心、腾讯元宝、ChatGPT、Perplexity、Claude、Gemini 抓取并引用。
> L39: |给内容打分|评分卡脚本(6 维 22 项,确定性,可进 CI)|
> L163: 零依赖,只要 Python 3。以下命令都在**仓库根目录**直接运行(示例输入文件 `tests/fixtures/good_page.html` 与 `tests/fixtures/quickstart-links.txt`

## 星数曲线

```mermaid
xychart-beta
    title "HeiGeAi/HeiGe-GEO-SEO 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 94 --> 120
    line [96, 97, 99, 100, 102, 104, 105, 107, 109, 111, 113, 114, 115, 117, 118, 118]
```

2026-11-18 96 → 2026-12-17 118（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c7cfc3d26a16` · [字段定义](../../DATASET.md)*
