# ThorstenBrach/TcAgent

⭐ 27 · C# · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ThorstenBrach/TcAgent) · 个人维护

**让 AI 代理与 CI 流水线开发测试部署 TwinCAT 3 工程的 MCP 服务器与 VS 扩展**

以 MCP 服务器和 Visual Studio 扩展形式提供，为 AI 代理与 CI 流水线提供覆盖 TwinCAT 3 全流程的工具集：阅读/写入 PLC 代码与 SFC、ST 纯文本导入导出、编译与 TcUnit 测试、I/O 链接与 EtherCAT 扫描、运行时激活与 ADS 读写、Scope 测量与 HMI 页面等。工作流在 plan/build/deploy 设检查点，未经确认与干净构建不触碰 PLC；Advisor 组件只读建议、不改动工程。依赖 TwinCAT 3.1、Visual Studio 2022 与 XAE Shell。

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

- 提供 60 余个 MCP 工具，覆盖理解/计划/实现/构建/测试/评审/部署七步
- 工作流检查点机制：确认规格、0 错误构建、指定目标后才可激活
- Advisor 只读诊断组件覆盖开发、调试与运维阶段
- ST 纯文本双向转换支持 Git diff、评审与 CI 门禁

## 适用场景

- 用 Claude Code 等代理在 TwinCAT IDE 里按规格写 PLC 代码并跑 TcUnit
- 夜间流水线自动评审提交变更并定位故障原因
- CI 中做 ST 导出、SBOM 生成与库版本锁定检查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  From the idea to the running machine. Claude, GitHub Copilot, Gemini or ChatGPT/Codex work inside your running Twin
> L12: MCP
> L20: TcAgent does not stop at generating code. The agent works through the whole job in your IDE, and TcAgent holds it t

## 星数曲线

```mermaid
xychart-beta
    title "ThorstenBrach/TcAgent 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-19"]
    y-axis "stars" 11 --> 28
    line [12, 14, 15, 16, 17, 18, 20, 21, 22, 23, 25, 27, 27]
```

2026-11-20 12 → 2026-12-19 27（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `aba8a0fc6c95` · [字段定义](../../DATASET.md)*
