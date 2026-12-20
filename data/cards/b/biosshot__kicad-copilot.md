# biosshot/kicad-copilot

⭐ 54 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/biosshot/kicad-copilot) · 个人维护

**面向 KiCad 的 MCP 服务器：让 AI agent 用自然语言操作原理图与 PCB**

以 MCP 服务器形式接入 AI agent，直接读写 .kicad_pro/.kicad_sch/.kicad_pcb 文件，无需 KiCad 插件或 IPC。功能覆盖元件级原理图生成与修改、层级工程管理、可恢复检查点、通过 JavaScript DSL 描述约束的 PCB 布局生成、本地布线（自托管 KRT 后端）、覆铜创建，以及调用原生 kicad-cli 完成 ERC/DRC/导出。设计分析工具返回紧凑的 token 高效结果；要求 Node.js 20.19+、KiCad 9/10、Python 3，仅支持 KiCad 9 与 10，其他主版本被拒绝。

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

- 通过 MCP 接口让 agent 按元件操作原理图，无需逐个编辑 KiCad 对象
- PCB 布局经 checkpoint 原子应用，布线使用本地管理的 KRT 后端
- 分析工具首次使用时下载经 SHA-256 校验的固定版本 kicad-happy
- 兼容 KiCad 9/10，文件格式与 CLI 行为覆盖范围之外的主版本被拒绝

## 适用场景

- 让 AI agent 按自然语言修改现有 KiCad 工程中的电路模块
- 用约束 DSL 生成 PCB 布局并在本地完成布线
- 批量导出 Gerber、BOM、3D 渲染等制造文件
- 对原理图与 PCB 做跨域检查与热/EMC 分析

## 场景标签

 · 领域:EDA/电子设计自动化

## 证据(README 行号)

> L3: AI-powered MCP server for KiCad. Create and modify schematics from natural language, search real components, work wi
> L24: KiCad Copilot gives AI agents a high-level, file-oriented interface to KiCad:
> L95: Add the MCP server to your AI agent.

## 星数曲线

```mermaid
xychart-beta
    title "biosshot/kicad-copilot 星数(近 14 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 20 --> 57
    line [23, 24, 36, 37, 45, 46, 47, 49, 50, 51, 52, 53, 54, 54]
```

2026-11-21 23 → 2026-12-20 54（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c5b2a34f7410` · [字段定义](../../DATASET.md)*
