# ZeZhan/aurix-ai-agent

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/ZeZhan/aurix-ai-agent) · [官网](https://zezhan.github.io/aurix-ai-agent/) · 组织维护 · 中文 README

**用自然语言生成、构建并烧录 Infineon AURIX 固件的 VS Code 助手**

以 VS Code 扩展与 Python MCP 服务器的形式提供，依赖 GitHub Copilot Agent 模式：基于内置 AURIX 文档检索、公开 iLLD 驱动库与代码示例，由 AI 生成或修改固件代码，经 TriCore GCC 构建，并通过 AURIX Flasher 烧录到开发板。附 4 个内置技能文件（行为实现、设备间移植、iLLD 查询等）与可选的 TCF 调试 MCP 闭环（断点、读取变量/寄存器）。限制：打包 VSIX 仅支持 Windows x64，需要已安装 AURIX Development Studio 或 Configuration Studio。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 工具集：建项目、GCC 构建、烧录、示例导入、文档检索（带 PDF 页引用）
- 内置 4 个 AURIX 技能工作流（PWM/UART/ADC、跨设备移植、iLLD API 查询等）
- 可选 AI 调试闭环：断点、单步、读取变量与外设寄存器，失败自动修复重建
- 全部基于免费工具链（GCC、AURIX Flasher、公开 iLLD 与示例）

## 适用场景

- 从空工程用一句话生成 LED/UART/CAN 应用并烧录到 TC375/TC4D7 开发板
- 将其他 MCU 平台的电机控制 demo 移植到 AURIX 并输出移植报告
- 让 AI 在调试会话中验证 CAN FD 帧收发与错误计数器
- 按板卡手册查询引脚与有源电平并生成带出处引用的代码

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: **AURIX AI Agent is a firmware development assistant powered by GitHub Copilot and the Model Context Protocol (MCP) 
> L136: Copilot calls these AURIX MCP tools automatically when relevant:
> L167: - **Windows x64.** The packaged VSIX is currently built for `win32-x64` only.

## 星数曲线

```mermaid
xychart-beta
    title "ZeZhan/aurix-ai-agent 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-13", "2027-01-02"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-03 15 → 2027-01-02 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `058b8d3cb3de` · [字段定义](../../DATASET.md)*
