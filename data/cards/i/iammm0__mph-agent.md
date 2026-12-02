# iammm0/mph-agent

⭐ 46 · Python · NOASSERTION · 推送 2026-11-09 · [GitHub](https://github.com/iammm0/mph-agent) · [官网](https://mphagent.site) · 个人维护 · 中文 README

**把自然语言建模需求转为 COMSOL .mph 文件的桌面 Agent**

面向 COMSOL Multiphysics 6.3 的开源建模智能体，以 Tauri 桌面应用与 CLI 形式提供。用户用自然语言描述几何、材料、物理场、网格、研究和求解，程序规划步骤并调用本机已授权的 COMSOL Java API，分阶段写出可回看排错的 .mph 文件。提供 /discuss、/plan 讨论确认机制，支持技能库、案例库及导入本机 COMSOL 文档构建本地知识库。需本机持有正版 COMSOL 6.3 许可，仅通过官方公开 API 调用，不含 COMSOL 核心代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言生成几何、材料、物理场、网格、研究和求解的完整仿真流程
- /discuss、/plan 模式先讨论确认再执行，各阶段单独保存 .mph
- 支持 DeepSeek、Kimi、Ollama 或 OpenAI 兼容接口作为 LLM 后端
- 桌面应用内置 Java 11，可配置 LLM 与 COMSOL 路径并查看推理过程

## 适用场景

- 用中文描述物理建模需求，自动生成可在 COMSOL 中打开的模型文件
- 分阶段追踪建模过程，逐阶段回看和排错
- 导入本机 COMSOL 文档构建本地知识库辅助建模

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: mph-agent 是面向 **COMSOL Multiphysics 6.3** 的开源建模智能体。在桌面应用里用自然语言描述几何、材料、物理场和研究，它会规划步骤、调用本机已授权的 COMSOL Java API，并按阶段写出
> L33: - 用自然语言生成几何、材料、物理场、网格、研究和求解
> L17: 当前官方测试范围：**Windows x64**、**macOS Apple Silicon**。需要本机已安装正版 COMSOL 6.3，并配置一个 LLM 后端（DeepSeek、Kimi、Ollama 或 OpenAI 兼容

## 星数曲线

```mermaid
xychart-beta
    title "iammm0/mph-agent 星数(近 7 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-29", "2026-12-02"]
    y-axis "stars" 41 --> 47
    line [43, 44, 42, 46, 45, 46, 46]
```

2026-10-30 43 → 2026-12-02 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `9d2e3e246681` · [字段定义](../../DATASET.md)*
