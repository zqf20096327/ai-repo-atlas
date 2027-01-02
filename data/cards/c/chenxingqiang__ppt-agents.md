# chenxingqiang/ppt-agents

⭐ 32 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/chenxingqiang/ppt-agents) · 个人维护

**把 Markdown 讲义批量转成可编辑 PPTX 的 Python 工具**

以命令行与 Python API 两种方式提供：将单个或目录下多个 Markdown 文件转换为可编辑的 .pptx 演示文稿，按 `---` 分隔线或标题层级切分幻灯片，渲染标题、列表、表格与演讲者备注；支持 simple/detailed 两种模式、复用外部 .pptx 模板布局、并行批处理；`kit` 命令一键生成课件包（演示文稿 + 讲义 Markdown + JSON 质量报告）。当前实现为确定性生成器，不调用 LLM、不运行 agent 循环；尚不生成图片、图表与自由版式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Markdown → 可编辑 PPTX，支持单文件与目录批量转换（-j 并行）
- 支持复用外部 .pptx 模板布局，缺失类别自动回退到相近布局
- kit 命令一键产出课件 + 讲义 + 质量报告 JSON
- 提供程序化调用接口（PPTGenerator / compile_markdown_file）

## 适用场景

- 把课程讲义或大纲 Markdown 批量转成课件
- 基于公司 .pptx 模板统一生成汇报演示文稿
- 导出含演讲备注的讲义 Markdown 用于教学

## 场景标签

 · 领域:办公/文档转换工具

## 证据(README 行号)

> L3: A Python tool that converts Markdown files into editable PowerPoint (`.pptx`) decks.
> L5: The current implementation is a deterministic Markdown-to-PPTX generator. It does not call an LLM or run an agent lo

## 星数曲线

```mermaid
xychart-beta
    title "chenxingqiang/ppt-agents 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-12-04 32 → 2027-01-02 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7eae68ae0c2f` · [字段定义](../../DATASET.md)*
