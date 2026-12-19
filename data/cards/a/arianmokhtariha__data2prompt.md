# arianmokhtariha/data2prompt

⭐ 29 · Python · MIT · 推送 2026-10-29 · [GitHub](https://github.com/arianmokhtariha/data2prompt) · 个人维护

**给数据科学项目把 CSV/Excel/数据库打包成适配 LLM 上下文的 CLI 工具**

Python 编写的命令行工具，将整个数据密集型项目编译为单个面向 AI 的文件：对 CSV、Excel、SQLite、Parquet、Jupyter notebook 等格式逐表计算列统计与示例行摘要，而非逐行粘贴原始文本；支持 --budget 按 token 预算裁剪输出、XML/Markdown 两种输出格式、.env 值隐藏与 .gitignore 排除，token 计数在本地完成。定位为数据科学生命周期中 Context Engineering 阶段的工具，面向需要把数据项目喂给聊天模型或 API 的数据科学从业者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐表列统计（缺失数、min/max/均值/中位数/众数）+ 随机示例行的摘要方式
- --budget 按 token 预算自动裁剪，优先保留列统计
- notebook 清洗：保留代码/输出/报错，检测乱序运行并警告
- .env 值隐藏、只读打开数据库、本地 token 计数不上传

## 适用场景

- 把数据分析项目打包后粘贴到上下文受限的聊天应用
- 为不同模型上下文窗口生成对应大小的项目摘要
- 在保留数据结构的同时避免秘密值外泄

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L12:  Turn data-heavy projects into LLM context that actually fits.
> L13:  One command packs your CSVs, spreadsheets, notebooks and databases into a
> L130: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "arianmokhtariha/data2prompt 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-12-19"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 29]
```

2026-11-20 27 → 2026-12-19 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `43f8aa7450e7` · [字段定义](../../DATASET.md)*
