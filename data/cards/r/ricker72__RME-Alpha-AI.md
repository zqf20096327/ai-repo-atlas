# ricker72/RME-Alpha-AI

⭐ 13 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ricker72/RME-Alpha-AI) · [官网](https://ricker72.github.io/) · 个人维护

**面向 OpenTibia 的桌面地图编辑器，带 AI 辅助地图提案与校验**

Windows 桌面版 OpenTibia 地图编辑器：提供地图查看、笔刷、生物/刷怪点显示与 OTBM 校验等编辑功能，并内置 AI Studio/Planner，将用户对地图改动的描述转为提案与预览，经认证的核心工作流校验后才应用修改，AI 无直接写图接口。通过 MCP STDIO 代理可接入 MCP 客户端操作运行中的编辑器。AI provider 为可选项，需自行配置凭证；需自备 Tibia 客户端资产文件。项目处于活跃开发阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 提案—预览—认证校验—审批后才应用的编辑流程，AI 无原始 tile/OTBM 写入接口
- 支持 Ollama 本地模型与 OpenRouter/NVIDIA/PaxSenix/自定义 OpenAI 兼容端点
- 提供本地 STDIO MCP 代理，供 MCP 客户端连接运行中的编辑器
- OTBM 校验、笔刷、生物/刷怪点显示等编辑工具

## 适用场景

- 编辑和维护 OpenTibia 服务器地图与客户端资产
- 用自然语言描述地图改动，生成提案并校验后应用
- 通过 MCP 客户端以工具方式操作运行中的地图编辑器
- 本地 Ollama 模型环境下做 AI 辅助地图规划

## 场景标签

 · 领域:游戏开发/工具

## 证据(README 行号)

> L23: RME Alpha AI combines a desktop map editor with AI-assisted planning. Describe a map change, review the generated p
> L31: |Map editing|Windows desktop editor for OpenTibia maps and client assets.|
> L34: |Validation and safety|Certified edit operations, OTBM validation, preview, and visual QA before changes are commit

## 星数曲线

```mermaid
xychart-beta
    title "ricker72/RME-Alpha-AI 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-17", "2026-12-28", "2026-12-30"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-10 10 → 2026-12-30 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9d9bb5b9fa03` · [字段定义](../../DATASET.md)*
