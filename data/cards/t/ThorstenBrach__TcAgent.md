# ThorstenBrach/TcAgent

⭐ 29 · C# · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ThorstenBrach/TcAgent) · 个人维护

**让 AI agent 与 CI 流水线开发、构建、测试、部署 TwinCAT 3 项目的 MCP server 与 VS 扩展**

以 MCP server 和 Visual Studio 扩展形式提供，接入 Claude、GitHub Copilot、Gemini、ChatGPT/Codex 等 agent，在 TwinCAT 3 IDE 与 CI 流水线中完成 PLC 代码编写、构建、TcUnit 测试、I/O 配置与运行时部署。七步工作流（理解、计划、实现、构建、测试、评审、部署）在计划、构建、部署处设检查点，需用户确认。另提供 Advisor 只读诊断（夜间/提交/流水线触发及现场实时模式）、面向现场人员的 Web Advisor、离线 inline 补全与离线 Whisper 语音输入。MIT 许可。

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

- 七步工作流含 plan/build/deploy 检查点，部署需用户确认
- MCP 工具覆盖 PLC 代码读写、SFC、I/O 扫描、TcUnit 测试与部署
- Advisor 与 Web Advisor 只读诊断，Web Advisor 仅读取不改项目
- 离线 inline 补全（本地小模型）与离线 Whisper 语音输入

## 适用场景

- 用自然语言提示让 agent 完成 PLC 功能块编写与测试
- 在 CI 流水线中无 AI 运行检查、构建与 TcUnit 测试
- 调试与运维阶段读取 PLC 状态诊断故障原因
- 现场操作人员通过浏览器页面询问设备不启动的原因

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  From the idea to the running machine. Claude, GitHub Copilot, Gemini or ChatGPT/Codex work inside your running Twin
> L12: MCP
> L23:  The whole job in seven steps: understand, plan, implement, build, test, review, deploy. TcAgent enforces checkpoin

## 星数曲线

```mermaid
xychart-beta
    title "ThorstenBrach/TcAgent 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-23", "2026-12-31", "2027-01-02"]
    y-axis "stars" 20 --> 30
    line [21, 22, 23, 25, 27, 28, 29, 29]
```

2026-12-03 21 → 2027-01-02 29（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `41f9c67427b4` · [字段定义](../../DATASET.md)*
