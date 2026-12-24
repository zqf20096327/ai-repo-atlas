# oaslananka/kicad-mcp-pro

⭐ 324 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/oaslananka/kicad-mcp-pro) · [官网](https://oaslananka.github.io/kicad-mcp-pro/) · 个人维护

**给 EDA 工程师的 KiCad MCP 服务器：AI 代理驱动原理图/PCB 审查**

面向 KiCad EDA 工作流的 Model Context Protocol 服务器，暴露工具、资源与提示，覆盖原理图、PCB、ERC/DRC 验证、DFM 检查、BOM 分析与制造导出。默认以含 25 个只读审查工具的 bounded profile 启动，可用 build/release 等模式进行受控编辑与人工门禁交接。ERC/DRC 与导出调用 KiCad 自身引擎；信号完整性等工具为一阶闭式估算（约 5–10% 精度）。经 uv/npx 安装，支持 stdio 与 Streamable HTTP，可选 Cloud 远程接入。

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

- 默认 25 个只读审查工具的渐进式披露 profile，编辑需显式切换模式
- ERC/DRC 与导出管线驱动 KiCad 自身引擎，人工门禁的 release 工作流
- stdio 与 Streamable HTTP 双传输，附浏览器 dashboard 与本地 HTTP 端点
- kicad_capability_parity() 报告对 KiCad 可编程面的覆盖比例（当前 76.6%）

## 适用场景

- 让 AI 代理审查 KiCad 工程的 ERC/DRC 与 DFM 问题
- 生成制造所需的 BOM 与导出文件前做首过检查
- 通过浏览器 dashboard 本地查看与管理 KiCad 项目

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L36: KiCad MCP Pro is a Model Context Protocol server for KiCad EDA workflows. It exposes tools, resources, and prompts 
> L38: The server now starts with the bounded `default` profile: 25 read-only review tools instead of the complete expert 
> L5:  Drive KiCad schematic, PCB, DRC/ERC, DFM, and manufacturing review from any MCP-capable AI agent.

## 星数曲线

```mermaid
xychart-beta
    title "oaslananka/kicad-mcp-pro 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 224 --> 333
    line [233, 238, 242, 245, 244, 250, 252, 255, 257, 262, 268, 274, 287, 292, 295, 296, 297, 299, 303, 304, 306, 307, 316, 319, 324]
```

2026-11-25 233 → 2026-12-24 324（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e5221d24ec4e` · [字段定义](../../DATASET.md)*
