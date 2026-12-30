# luohui1/PDDPPT

⭐ 9 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/luohui1/PDDPPT) · 个人维护 · 中文 README

**面向学术/路演场景的原生可编辑 PPTX 生成引擎与 Agent 技能**

以 371+ 套公开设计师母版为素材库的 Python 命令行引擎：通过母版检索拼装、OOXML 原位编译与 u2net 抠图，生成 PowerPoint/WPS 中可二次编辑的 .pptx（含内嵌 .xlsx 的 22 种 3D/2.5D 图表）。支持 arXiv/PDF 论文原图提取、用户自带模板非破坏拆解、渲染质检与隐私脱敏。内置 SKILL.md 并可挂载为 MCP Server，供 AI 编程助手调用。引擎代码 MIT 许可；云端母版与字体仅限个人学习与学术科研、禁止商用；高清渲染在 Windows 依赖本机 PowerPoint COM。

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

- 生成 100% 原生 OOXML 可编辑 .pptx，含 22 种内嵌 .xlsx 的 3D/2.5D 图表
- openppt paper-figs 从 arXiv/PDF 提取 300-DPI 论文原图与图注
- 内置 SKILL.md 与 openppt mcp，暴露 9 个工具供 AI Agent 调用
- catalog 色系轮转采样与跨轮次冷却机制挑选母版

## 适用场景

- 为创新创业大赛制作 3D 路演 PPT
- 基于 arXiv 论文或本地 PDF 生成组会与答辩演示
- 用自有企业/高校模板非破坏性改写新汇报
- 让 Claude Code 等 AI 助手通过技能或 MCP 直接产出成品 PPT

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: ### 基于 371+ 套真实设计师母版、神经网络分层合成与原生 OOXML 无损改写的 AI 演示文稿引擎
> L119: ## 🤖 AI Agent Skill 与 MCP 接入
> L143: 在支持 MCP（Model Context Protocol）的客户端配置文件中加入以下 `stdio` 服务，即可直接暴露 `openppt_assemble`、`openppt_rewrite`、`openppt_build

## 星数曲线

```mermaid
xychart-beta
    title "luohui1/PDDPPT 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30"]
    y-axis "stars" 2 --> 10
    line [3, 5, 6, 7, 8, 9, 9]
```

2026-12-18 3 → 2026-12-30 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8d9a40dd0da1` · [字段定义](../../DATASET.md)*
