# Arienax/gxworks-agent

⭐ 101 · Python · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/Arienax/gxworks-agent) · 个人维护

**三菱 PLC 工程工具：MCP 接入自选模型，生成与校验 Ladder/ST 工程**

面向三菱 PLC 工程的工具集，含两个交付物：MCP 服务器（stdio，供 Codex/Claude Desktop/DeepSeek Harness 等 MCP 客户端接入）与打包的 Web 工作台。核心机制是对 GX Works2/3 工程文件做离线解析与对象级编辑（Ladder/ST/FBD/SFC）、基于 version_id 的版本化保存与诊断、确定性语义检查；安装了 GX Works2/3 时可执行本地编译、程序检查、保存与冷重开。描述提到结构化事实图谱与 CPU 感知 RAG（实体/FTS5-BM25/Dense/LSA、RRF）。仅提供 Windows x64 包，内含自带 Python 运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 MCP stdio 服务器与 Web 工作台两种入口，本地模式运行可写工作区
- 对 .gxw/.gx3 工程离线解析、编辑与检查，无需安装厂商软件
- 安装 GX Works2/3 后可执行本地编译、程序检查、保存与冷重开并逐项报告结果
- FX3→FX5、Q/L→iQ-R 的 ST 迁移诊断（依据手册给出建议）

## 适用场景

- 在 MCP 客户端中让模型读写与生成三菱 PLC 工程
- 离线编辑现有 .gxw/.gx3 工程并保留未知记录
- 对旧 CPU 项目的 ST 代码做迁移检查后迁移到 FX5/iQ-R
- 本地 GX Works 环境中自动化编译、检查与版本保存

## 场景标签

`RAG` `代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: GXWorks Agent is an engineering toolkit for Mitsubishi PLCs. Connect your own model over MCP, or use the bundled Web
> L61: 1. **Import a project:** Drop a `.gxw` file into the Web chat or choose **Import GXW**. In MCP `local` mode, call `
> L104: GX Works3 uses a dedicated MCP file workflow. Standard Web project creation continues to use GX Works2. Offline in

## 星数曲线

```mermaid
xychart-beta
    title "Arienax/gxworks-agent 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 28 --> 107
    line [34, 35, 37, 39, 41, 46, 49, 50, 51, 53, 54, 55, 57, 60, 63, 73, 81, 85, 88, 90, 96, 101]
```

2026-11-18 34 → 2026-12-17 101（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 low · 依据 README sha `d66deef0e8a5` · [字段定义](../../DATASET.md)*
