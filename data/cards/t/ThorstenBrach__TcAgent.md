# ThorstenBrach/TcAgent

⭐ 28 · C# · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ThorstenBrach/TcAgent) · 个人维护

**让 AI agent 编写、构建、测试并部署 TwinCAT 3 PLC 项目的 MCP server 与 VS 扩展**

以 MCP server 和 Visual Studio 2022 扩展两种形态提供，向 Claude Code、GitHub Copilot、Gemini、ChatGPT/Codex 等 agent 开放约上百个 TwinCAT 3 工具：读写 PLC 代码、SFC 步链、I/O 链接、构建、TcUnit 测试、静态分析、激活部署。工作流按七步推进，在 plan/build/deploy 处设检查点，未经干净构建与用户确认不触达 PLC。附带 Advisor 组件随项目读取与建议但不改动项目。另有本地运行的 ST 内联补全与离线 Whisper 语音输入，默认关闭。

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

- MCP server 提供 TwinCAT 全流程工具：代码读写、构建、TcUnit 测试、I/O 配置、部署激活
- 工作流检查点机制：未经干净构建、允许目标与用户确认不写入 PLC
- Advisor 组件覆盖开发/调试/运行三阶段，只读取与建议、不改动项目
- 本地运行的 ST 内联补全与离线 Whisper 语音输入，代码不出本机

## 适用场景

- 用对话式 agent 在 TwinCAT IDE 中按规范编写并测试 PLC 代码
- 在 CI 管线中无 AI 运行相同的构建、测试与部署步骤
- 调试期让 Advisor 读取运行数据解释工位卡停原因
- 对 PLC 项目导出 ST 文本做 Git 审查与批量编辑

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  From the idea to the running machine. Claude, GitHub Copilot, Gemini or ChatGPT/Codex work inside your running Twin
> L12: MCP

## 星数曲线

```mermaid
xychart-beta
    title "ThorstenBrach/TcAgent 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-23", "2026-12-24"]
    y-axis "stars" 16 --> 29
    line [17, 18, 20, 21, 22, 23, 25, 27, 28, 28]
```

2026-11-25 17 → 2026-12-24 28（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `af2213d4adbd` · [字段定义](../../DATASET.md)*
