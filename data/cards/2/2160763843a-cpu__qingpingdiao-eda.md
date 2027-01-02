# 2160763843a-cpu/qingpingdiao-eda

⭐ 4 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/2160763843a-cpu/qingpingdiao-eda) · [官网](https://jlc-ext.com/item/mxhyc/jlceda-qingpingdiao) · 个人维护 · 中文 README

**面向嘉立创EDA用户的AI电路仿真与参数调优Agent**

面向嘉立创EDA专业版用户的电路仿真与自动调优工具，提供三种形态：官方.eext插件、含17个MCP工具的MCP Server、独立CLI（qpd）。解析.epro2/.eprj3等原生工程文件，调用内置ngspice-47执行DC/AC/SOA/热/PDN/EMI仿真，输出离线中文HTML+SVG报告，并支持E系列参数寻优与带.bak快照的原子改参回写。已上架嘉立创扩展广场与PyPI，多模型矩阵见README实测章节。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 解析嘉立创EDA原生工程并内置ngspice-47执行真实物理仿真
- MCP Server暴露17个闭环工具，可接入支持MCP的AI编程助手
- 体检默认严格只读，ECO回写带.bak快照、原子落盘与fatal故障拒改机制
- 内置9套自包含基准工程，pytest可离线复现

## 适用场景

- 对嘉立创EDA工程做全板体检与仿真诊断
- 通过AI助手自动编排审计、仿真与改参回写流程
- 输出PDN阻抗、结温与环路稳定性波特图报告
- 导出立创基础库BOM ECO与固件校准头文件

## 场景标签

 · 领域:EDA/电子设计自动化

## 证据(README 行号)

> L16: **清平调（`v1.2.5`）是面向嘉立创EDA专业版（JLCEDA Pro）的开源 AI 电路仿真、全板主动体检与自动调优引擎。**
> L17: 它通过 **嘉立创EDA 官方插件（`.eext`） + MCP Server（`qpd-mcp`，17 工具） + 独立 CLI（`qpd`）**，将原生工程解析（`.epro2`/`.epru`/`.eprj3`/`.esch
> L96: - **暴露 17 个闭环 MCP 工具**：
> L101: - **配合标准 Agent Skill**：将 `skills/qingpingdiao/SKILL.md` 注册到你的 AI 助手技能目录，即可按标准工程流程自动编排审计、大板子电路提取、仿真与安全 ECO 回写。

## 星数曲线

```mermaid
xychart-beta
    title "2160763843a-cpu/qingpingdiao-eda 星数(近 3 点)"
    x-axis ["2026-12-23", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-23 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `7e90d6ac5bd9` · [字段定义](../../DATASET.md)*
