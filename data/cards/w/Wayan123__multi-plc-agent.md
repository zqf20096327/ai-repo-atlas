# Wayan123/multi-plc-agent

⭐ 55 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Wayan123/multi-plc-agent) · 个人维护 · 中文 README

**让 AI agent 在 9 家 PLC 工程软件中写梯形图的 MCP 服务器**

一个 MCP 服务器项目，将三菱 GX Works2、西门子 TIA Portal、欧姆龙 CX-Programmer 与 Sysmac Studio、CODESYS、施耐德 Machine Expert - Basic、台达 WPLSoft/DIADesigner、Outseal Studio、海为 Haiwell Happy 等工程工具封装为带厂商前缀的工具集，供 AI agent 调用生成梯形图程序。每个后端保留独立审批流与安全检查，作用于在线 PLC 或删除项目内容的工具不对外暴露。已验证后端以'写入-编译 0 错误-回读一致'流程确认，未勾选项为计划支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 已验证 9 个厂商/平台共 11 个工具的后端，覆盖三菱/西门子/欧姆龙/CODESYS/施耐德/台达/倍福/Outseal/海为
- 每个工具一个 MCP 服务器，统一以厂商前缀暴露为一台服务器
- 各后端独立审批流与安全检查，在线 PLC 操作类工具不暴露
- 提供可复现示例目录（数字/模拟 I/O、Modbus、交通灯等）及编译回读证据

## 适用场景

- 让 AI agent 按自然语言指令在三菱/西门子/欧姆龙等 PLC 软件中生成梯形图程序
- 为不同品牌的 PLC 编程工具统一接入一套 MCP 工具接口
- 教学场景下离线编写并编译演示用梯形图示例

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: One MCP server that lets an AI agent write ladder logic in many PLC engineering tools: Mitsubishi GX Works2, Siemens
> L7: multi-plc-agent starts one MCP server per tool, gives every tool a vendor prefix (`mitsubishi_`, `siemens_`, `omron_
> L15: A box is checked only after the tool was run on real software: program written, compile/build with 0 errors, and re

## 星数曲线

```mermaid
xychart-beta
    title "Wayan123/multi-plc-agent 星数(近 22 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 17 --> 58
    line [20, 21, 22, 26, 28, 31, 33, 34, 35, 36, 40, 41, 43, 45, 47, 48, 49, 51, 52, 53, 55, 55]
```

2026-11-29 20 → 2026-12-28 55（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `47cddaa5943e` · [字段定义](../../DATASET.md)*
