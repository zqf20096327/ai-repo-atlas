# EvoTestOps/AISysRev

⭐ 23 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/EvoTestOps/AISysRev) · 组织维护

**面向科研人员的 LLM 系统综述筛选工具**

AISysRev 是运行于浏览器的 Web 应用，为系统文献综述提供基于 LLM 的题录-摘要筛选支持，另支持基于 PDF 的全文筛选。数据全部本地存储；导入 Scopus CSV 或 GitHub 仓库数据后，用户定义纳入/排除标准，由 OpenRouter、OpenAI 或本地模型对每条文献输出二元判定、1-7 评分或纳入概率，支持零样本/少样本提示、自定义版本化提示词、逐标准逻辑组合、多任务一致性统计（Gwet's AC1）与 CSV/HTML 导出。支持 Zotero/EndNote XML 批量挂载 PDF。自称 MVP，部分功能缺失。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LLM 筛选输出二元判定、1-7 评分或纳入概率，可人工并行评审
- 支持零样本/少样本、自定义版本化提示词与逐标准 AND/OR 逻辑
- PDF 全文筛选按标准检索最相关段落（需 OpenAI/OpenRouter 嵌入）
- 基于 Docker 容器运行，数据本地存储，支持任务并行与取消

## 适用场景

- 系统综述的题录-摘要阶段批量筛选文献
- 为 GitHub 软件工具按纳入/排除标准做筛选
- 对比多个 LLM 在同一筛选任务上的判定一致性
- 结合 Zotero 自动获取 PDF 后做全文筛选

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L15: The AISysRev web-application offers research-backed and AI-based support for Systematic Literature Reviews. Current
> L27: |Study selection (title-abstract)|✅ Supported|LLM-based and manual screening. See Title-abstract screening.|
> L143: AISysRev runs entirely in Docker containers: the frontend, backend, database, Redis and the Celery workers. Docker

## 星数曲线

```mermaid
xychart-beta
    title "EvoTestOps/AISysRev 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-14", "2026-12-22"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-23 22 → 2026-12-22 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2f4a46fca1c5` · [字段定义](../../DATASET.md)*
