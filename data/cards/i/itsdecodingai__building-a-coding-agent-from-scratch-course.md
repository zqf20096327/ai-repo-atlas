# itsdecodingai/building-a-coding-agent-from-scratch-course

⭐ 1,419 · Python · Apache-2.0 · 推送 2026-10-24 · [GitHub](https://github.com/itsdecodingai/building-a-coding-agent-from-scratch-course) · 组织维护

**从零构建编码代理的免费开源课程（8篇文章+6视频）**

Decoding AI 与 Modal、Opik、Kitaru 合作的开源课程，共 8 篇文章与 6 个视频，配套一个名为 decode 的编码代理代码库，读者从裸代理循环开始逐步实现工具、技能、权限层、沙箱、记忆、压缩、会话录制回放、子代理扇出与评测等 harness 组件。代理框架用 Pydantic AI，LLM 后端可选 Modal 自托管开源权重、OpenRouter 或 Gemini，沙箱支持本地 Docker 与远程 Modal，评测与追踪用 Opik 和 Kitaru。运行需设 LLM API key，无需 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 篇文章 + 6 个视频 + 1 个配套代码库，Apache-2.0 许可
- 覆盖 9 个工具的代理循环、权限层与 Docker/Modal 沙箱
- 19 任务基准与回归套件的评测设计（Opik 追踪、Kitaru 录制回放）
- 通过 Modal 部署无头代理，可由 CLI/webhook/cron 触发并行子代理

## 适用场景

- 我想系统学习编码代理 harness 的工程模式
- 我想给自己的代理应用补上评测与回归测试流程
- 我想把无头代理部署到云端按 cron/webhook 触发

## 场景标签

`编码 Agent` `模型评测` `教程课程` · 领域:编码与开发

## 证据(README 行号)

> L6:  Open-source course
> L37: ## 📖 About This Course
> L217: **Engineers who learn by building.** You finish with a working coding agent that teaches you harness engineering p

## 星数曲线

```mermaid
xychart-beta
    title "itsdecodingai/building-a-coding-agent-from-scratch-course 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1220 --> 1437
    line [1238, 1246, 1250, 1254, 1263, 1301, 1313, 1321, 1324, 1333, 1337, 1344, 1346, 1348, 1356, 1361, 1368, 1371, 1378, 1379, 1385, 1401, 1411, 1414, 1415, 1419]
```

2026-11-24 1,238 → 2026-12-23 1,419（+181）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-21 · 置信度 high · 依据 README sha `f14b00e20c6b` · [字段定义](../../DATASET.md)*
