# zhaopeizhao41-ops/optiforge

⭐ 12 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/zhaopeizhao41-ops/optiforge) · 个人维护 · 中文 README

**光学工程师的 AI 原生光学设计工作室与 Zemax MCP 工具服务器**

基于 Electron + React 19 的桌面光学工程应用，内置 Optiland 物理内核（无外部依赖，含 2,095 条压缩玻璃目录），可选接入 Ansys Zemax OpticStudio ZOS-API 并一键热切换双引擎。提供 69 个 MCP 工具、15 个资源，覆盖多阶段人工门控设计 SOP、DLS/Hammer 优化、蒙特卡洛公差分析、无 SolidWorks 的 3D B-Rep CAD，以及 GB/T 13323 与 ISO 10110 单标准 DXF 图纸导出。面向光学/光机工程师，可注册到 Claude Desktop、Cursor、VS Code 等宿主运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双引擎架构：内置 Optiland 内核与可选 Zemax ZOS-API，UI 一键热切换
- 69 个 MCP 工具跨 7 个工程模块，支持注册到 6 类 agent 宿主
- 5 阶段人工门控设计 SOP 与制造规则预检（中心/边缘厚度、测试板限制等）
- GB/T 13323 / ISO 10110 矢量 DXF 图纸与 STEP AP214 实体导出

## 适用场景

- 在不安装 Zemax 的环境下完成 Cooke 三片式的光路追迹与优化
- 将 MCP 工具接入 Claude Desktop/Cursor 驱动多 agent 光学设计流程
- 生成符合国标或 ISO 10110 的加工图纸与光机装配交付物
- 用蒙特卡洛公差分析评估装调良率

## 场景标签

 · 领域:工业工程/光学设计工具

## 证据(README 行号)

> L3: **Dual-Engine AI-Native Optical Engineering Studio &amp; 69-Tool MCP Platform — built-in zero-dependency Optiland ph
> L42: Register **both** engines simultaneously in Claude Desktop, Cursor, VS Code, Codex CLI, Gemini CLI, or Antigravity 
> L116: 1. **Mandatory 5-Stage Human-Gated Design SOP**

## 星数曲线

```mermaid
xychart-beta
    title "zhaopeizhao41-ops/optiforge 星数(近 5 点)"
    x-axis ["2026-10-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 13
    line [3, 10, 11, 12, 12]
```

2026-10-26 3 → 2027-01-02 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `eb00cedfb078` · [字段定义](../../DATASET.md)*
