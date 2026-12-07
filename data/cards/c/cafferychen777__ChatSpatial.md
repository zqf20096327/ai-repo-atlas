# cafferychen777/ChatSpatial

⭐ 51 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/cafferychen777/ChatSpatial) · [官网](https://docs.cafferyang.com/) · 组织维护 · 中文 README

**通过自然语言运行空间转录组分析的 MCP server**

以 MCP server 形式提供空间转录组分析服务：将 67 个分析方法封装为 21 个 schema 校验的 MCP 工具，覆盖数据预处理、空间域识别、解卷积、细胞通信、轨迹推断、RNA 速度等 13 类分析；LLM 从注册表中选取工具与参数而非生成任意脚本，以提升工作流跨会话与跨客户端的可复现性。支持 STDIO 与 Streamable HTTP，兼容 Claude Desktop、Claude Code、Codex 等任意 MCP 客户端，面向空间转录组研究者。每次发布附无 LLM 调用的复现镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 21 个 schema 校验的 MCP 工具编排 67 个方法（13 类分析）
- schema-enforced 工具选择，替代任意 LLM 代码生成
- 支持 10x Visium、Xenium、Slide-seq v2、MERFISH、seqFISH 数据
- 每次发布提供 -repro 复现镜像，无需 LLM 即可复跑论文结果

## 适用场景

- 用自然语言对 Visium/Xenium 数据做空间域识别与基因表达可视化
- 对空间转录组数据做细胞类型解卷积与细胞通信分析
- 跨会话、跨客户端复现空间转录组分析流程

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L18: ChatSpatial replaces ad-hoc LLM code generation with **schema-enforced orchestration**. Instead of generating arbit
> L20: ChatSpatial exposes **21 schema-validated MCP tools** that orchestrate **67 spatial transcriptomics methods** acros
> L128: recorded during the manuscript experiments, without calling any LLM, and

## 星数曲线

```mermaid
xychart-beta
    title "cafferychen777/ChatSpatial 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 44 --> 52
    line [45, 46, 47, 48, 49, 50, 51, 51]
```

2026-11-07 45 → 2026-12-07 51（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `f775d2ab82f4` · [字段定义](../../DATASET.md)*
