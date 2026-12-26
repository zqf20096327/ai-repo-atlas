# ARMANDSnow/make-ur-Agent-writer

⭐ 23 · Python · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/ARMANDSnow/make-ur-Agent-writer) · 个人维护 · 中文 README

**面向小说作者的本地多 Agent 长篇续写/原创工作台**

本地运行的中文小说创作工作台：从一句立意原创，或导入 TXT/EPUB 选择续写起点，走「设定→大纲→细纲→正文」的九阶段流水线（切章、知识抽取与压缩、情节规划、写作、内外审、关系更新、滚动推进）。提供 Web 工作台与约 20 个 CLI 命令，含伏笔 TTL 管理、文风指纹与漂移检测、成本估算与写前守门。默认强制离线 mock 模式生成占位稿，启用真实模型才产生费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九阶段续写流水线：切章、知识抽取、情节规划、写作、审核、关系推进
- 伏笔管理（list/resolve/TTL）与文风 baseline/漂移检测
- 默认 mock-first 离线模拟，无需密钥即可运行全流程
- Web 工作台与 drive-book 长程驱动、恢复命令

## 适用场景

- 导入有权使用的 TXT/EPUB，从指定章节继续续写
- 从立意开始原创长篇，逐章确认走向
- 本机离线用 mock 流程演练完整创作工作流

## 场景标签

`AI 写作` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: 本地小说创作工作台。从一句立意开始原创，或导入有权使用的 TXT、EPUB，选择续写起点，确认故事走向，逐章写作和审稿。你可以对照细纲改稿，在重要剧情分歧处作决定。
> L17: OPENAI_MODEL=mock DRAGON_RAJA_SKIP_DOTENV=1 .venv/bin/python3 main.py web
> L45: |1. 导入与标准化|确认根目录及目标工作区支持小说，导入并标准化原文|✅|

## 星数曲线

```mermaid
xychart-beta
    title "ARMANDSnow/make-ur-Agent-writer 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-10", "2026-12-12", "2026-12-26"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 23]
```

2026-11-27 21 → 2026-12-26 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `70090c442294` · [字段定义](../../DATASET.md)*
