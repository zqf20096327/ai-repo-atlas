# ThorstenBrach/TcAgent

⭐ 28 · C# · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ThorstenBrach/TcAgent) · 个人维护

**面向 TwinCAT 3 开发者的 MCP server 与 VS 扩展，让 AI agent 编码、构建、测试和部署 PLC 项目**

提供 MCP server 和 Visual Studio 2022 扩展两种形态，使 Claude、GitHub Copilot、Gemini、ChatGPT/Codex 等 AI agent 能在 TwinCAT 3 IDE 与 CI 管线中工作：理解项目上下文、需求访谈、编写 PLC/ST 代码、检查与构建、运行 TcUnit 测试、静态分析、I/O 配置与在线部署，共七步流程并在 plan/build/deploy 处设置检查点。附带 Advisor 组件在开发、调试、运行阶段只读 advising。要求 TwinCAT 3.1、Visual Studio 2022 与 TwinCAT XAE Shell。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七步工作流（理解/计划/实现/构建/测试/审查/部署）并强制检查点
- 提供 tc_* 系列 MCP 工具覆盖 PLC 读写、SFC、I/O、TcUnit、Scope、HMI、Motion 等
- Advisor 组件以只读方式伴随项目，从开发到运维提供诊断建议
- 支持 ST 纯文本导出/导入、CycloneDX SBOM 与库锁定文件作为 CI 门禁

## 适用场景

- 用 AI agent 在 TwinCAT IDE 里按规则编写并验证 PLC 代码
- 在 CI 管线中无人值守地构建、测试和检查 TwinCAT 项目
- 调试与运维阶段让 Advisor 读取运行数据并定位故障原因

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  From the idea to the running machine. Claude, GitHub Copilot, Gemini or ChatGPT/Codex work inside your running Twin
> L12: MCP
> L20: TcAgent does not stop at generating code. The agent works through the whole job in your IDE, and TcAgent holds it t

## 星数曲线

```mermaid
xychart-beta
    title "ThorstenBrach/TcAgent 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-23", "2026-12-25"]
    y-axis "stars" 17 --> 29
    line [18, 20, 21, 22, 23, 25, 27, 28, 28]
```

2026-11-26 18 → 2026-12-25 28（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `bbc25ad8bfe7` · [字段定义](../../DATASET.md)*
