# oaslananka/kicad-mcp-pro

⭐ 329 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/oaslananka/kicad-mcp-pro) · [官网](https://oaslananka.github.io/kicad-mcp-pro/) · 个人维护

**连接 KiCad EDA 与 AI agent 的 MCP server：原理图/PCB 工作流**

面向 KiCad EDA 工作流的 Model Context Protocol server，通过工具、资源与提示暴露原理图、PCB、ERC/DRC 验证、DFM 检查、BOM 分析与制造导出自动化，采用受控编辑与人工把关的发布流程。服务器默认以只读的 `default` profile 启动（25 个评审工具），可用 `build`（受控写入）、`release`（制造交接）、`expert`/`full` profile 扩展。支持 stdio 与 Streamable HTTP 传输，提供浏览器 dashboard、CLI 安装与可选的 Cloud 远程连接；遥测默认关闭。信号完整性/热等工具为一阶估算，非场求解器替代。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认只读 profile 启动，含受控编辑与人工把关的发布工作流
- 支持 stdio 与 Streamable HTTP 两种传输方式，提供浏览器 dashboard
- ERC/DRC 与导出管线调用 KiCad 自身引擎，Capability parity 矩阵公开覆盖度（当前 76.6%）
- BOM 与 Gerber 导出、元件来源默认使用 JLCPCB 公共目录

## 适用场景

- 用 MCP-capable AI agent 驱动 KiCad 的原理图与 PCB 工作流
- 在提交制造前进行 ERC/DRC 验证与 DFM 检查
- 通过受控编辑与 undo 备份机制进行带审计的项目修改
- 本地或远程（Cloud 连接器）访问 KiCad 项目

## 场景标签

 · 领域:EDA/硬件设计自动化

## 证据(README 行号)

> L36: KiCad MCP Pro is a Model Context Protocol server for KiCad EDA workflows. It exposes tools, resources, and prompts 
> L38: The server now starts with the bounded `default` profile: 25 read-only review tools instead of the complete expert 

## 星数曲线

```mermaid
xychart-beta
    title "oaslananka/kicad-mcp-pro 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 234 --> 337
    line [242, 245, 244, 250, 252, 255, 257, 262, 268, 274, 287, 292, 295, 296, 297, 299, 303, 304, 306, 307, 316, 319, 324, 327, 329]
```

2026-11-27 242 → 2026-12-26 329（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f36329c1b08d` · [字段定义](../../DATASET.md)*
