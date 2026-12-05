# oaslananka/kicad-mcp-pro

⭐ 262 · Python · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/oaslananka/kicad-mcp-pro) · [官网](https://oaslananka.github.io/kicad-mcp-pro/) · 个人维护

**把 AI agent 连接到 KiCad 原理图/PCB 工作流的 MCP 服务器**

面向 KiCad EDA 工作流的 Model Context Protocol 服务器，暴露原理图、PCB、ERC/DRC 校验、DFM 检查、BOM 分析与制造导出等工具，通过受控写入与人审门槛的 release 工作流连接 AI agent。默认以 25 个只读审查工具的 bounded profile 启动，可选 build/release/expert 档位；遥测默认关闭；ERC/DRC 调用 KiCad 自身引擎，信号完整性等工具为一阶估算（约 5-10% 精度）。提供 PyPI/npm 包、CLI 与本地浏览器 dashboard。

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

- 默认 bounded profile 提供 25 个只读审查工具，写入需受控模式
- ERC/DRC 与导出管线驱动 KiCad 自身引擎
- 支持 stdio 与 Streamable HTTP 传输，含浏览器 dashboard
- capability parity 工具报告可驱动 KiCad 程序化接口的覆盖比例（76.6%）

## 适用场景

- 让 AI agent 读取和审查 KiCad 原理图与 PCB 设计
- 在制造前运行 ERC/DRC、DFM 检查与 Gerber 导出
- 通过浏览器 dashboard 本地管理 KiCad 项目审查流程

## 场景标签

 · 领域:EDA/开发工具链

## 证据(README 行号)

> L36: KiCad MCP Pro is a Model Context Protocol server for KiCad EDA workflows. It exposes tools, resources, and prompts 
> L38: The server now starts with the bounded `default` profile: 25 read-only review tools instead of the complete expert 
> L5:  Drive KiCad schematic, PCB, DRC/ERC, DFM, and manufacturing review from any MCP-capable AI agent.

## 星数曲线

```mermaid
xychart-beta
    title "oaslananka/kicad-mcp-pro 星数(近 25 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 138 --> 273
    line [170, 149, 188, 205, 208, 212, 215, 220, 222, 223, 225, 227, 229, 230, 232, 233, 238, 242, 245, 244, 250, 252, 255, 257, 262]
```

2026-11-02 170 → 2026-12-05 262（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `336245872959` · [字段定义](../../DATASET.md)*
