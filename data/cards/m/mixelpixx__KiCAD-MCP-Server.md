# mixelpixx/KiCAD-MCP-Server

⭐ 4,125 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mixelpixx/KiCAD-MCP-Server) · [官网](https://kicad.orchis.ai) · 个人维护

**让 Claude 等 AI 助手操作 KiCAD 完成 PCB 设计的 MCP 服务器**

基于 MCP 2025-06-18 规范实现的 Python/TypeScript 服务器，通过 KiCAD 的 Python API（SWIG）与实验性 IPC 后端，向 AI 客户端暴露项目状态与工具集：项目创建、原理图编辑、元件摆放、布线、DRC/ERC、自定义符号与封装生成、个人元件库管理、JLCPCB 目录查询（价格/库存）、经 Java/Docker 的 Freerouting 自动布线，并输出生产文件与快照日志。README 另声明其衍生项目 Konnect-EDA（Rust 原生插件，商业许可）已取代早前的 Konnect 仓库。面向使用 Claude Desktop、VS Code 等 MCP 客户端做 PCB 设计的电子工程师与爱好者。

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

- 自然语言驱动 KiCAD：摆放元件、生成自定义符号/封装、布线、DRC/ERC、导出生产文件
- JLCPCB 零件目录集成（价格与库存数据）与 Freerouting 自动布线（Java/Docker）
- 支持 Windows/Linux/macOS，配置 Claude Desktop 与 VS Code 客户端
- MIT 许可，Python+TypeScript MCP 服务器，基于 MCP 2025-06-18 规范

## 适用场景

- 用对话式指令在 KiCAD 中完成原理图与 PCB 布局
- 为标准库缺失的模块生成自定义符号与封装
- 查询 JLCPCB 零件价格库存并导出制造文件
- 接入 Freerouting 实现自动布线

## 场景标签

 · 领域:电子设计自动化（EDA）/开发工具

## 证据(README 行号)

> L63: **KiCAD MCP Server** is a Model Context Protocol (MCP) server that enables AI assistants like Claude to interact wi
> L71: - Project setup, schematic editing, component placement, routing, DRC/ERC, export
> L75: - **Freerouting integration** — automatic PCB routing via Java/Docker

## 星数曲线

```mermaid
xychart-beta
    title "mixelpixx/KiCAD-MCP-Server 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3523 --> 4179
    line [3577, 3596, 3612, 3628, 3652, 3670, 3735, 3789, 3806, 3818, 3836, 3862, 3881, 3894, 3904, 3931, 3948, 3962, 3986, 4006, 4019, 4034, 4044, 4065, 4087, 4109, 4125]
```

2026-11-27 3,577 → 2026-12-26 4,125（+548）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e743983d7fd9` · [字段定义](../../DATASET.md)*
