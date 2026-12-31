# jkdodin2003/proface-gpproex-mcp

⭐ 17 · C# · MIT · 推送 2026-12-26 · [GitHub](https://github.com/jkdodin2003/proface-gpproex-mcp) · 个人维护 · 中文 README

**让 AI 通过 MCP 无界面读写 GP-Pro EX 触摸屏工程**

面向 Pro-face GP-Pro EX（.prx/.prxe）工业 HMI 工程的 MCP Server、CLI 与 AI Skill，无需打开 GUI 即可完成工程创建、画面编写、19 类原生部件增删改、符号变量/报警/采样/多语言文本配置及原生 ao4 错误检查。采用 BYOI 设计：不捆绑专有二进制，运行时通过隔离的 .NET Framework 4.8 x86 worker 绑定本机安装的 GP-Pro EX V4.09+ 引擎，命令后自动释放文件锁。内含 231 个 HMI 型号与 132 个 PLC 驱动的本地目录，提供 22 个工具、3 个资源与 3 个提示。仅支持 Windows 10/11，需本机装有 GP-Pro EX。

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

- 22 MCP 工具 + 3 资源 + 3 提示，覆盖工程全生命周期与画面部件编辑
- BYOI：运行时绑定本机 GP-Pro EX V4.09+，不捆绑专有二进制
- 100% 无界面运行（隐藏窗口句柄为 0），含原生 ao4 错误检查与 --convert 回读校验
- 内含 231 个 HMI 型号与 132 个 PLC 驱动目录

## 适用场景

- 让 Claude/Cursor 等 AI agent 直接生成和修改 GP-Pro EX 触摸屏工程
- 在 CI 或无界面环境批量创建/转换 .prx/.prxe 工程并跑错误检查
- 为智能水厂等场景用声明式蓝图一键生成多画面 HMI 工程
- AI 编码代理按附带的 SKILL.md 流程进行带验证门禁的 HMI 组态

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: A production-grade, **100% Zero-GUI Headless** Model Context Protocol (MCP) Server for **Pro-face GP-Pro EX** (`.pr
> L12: Built with strict **BYOI (Bring Your Own Installation)**: zero proprietary Pro-face / Schneider Electric binaries a
> L20: - **22 MCP Tools + 3 MCP Resources + 3 MCP Prompts**:

## 星数曲线

```mermaid
xychart-beta
    title "jkdodin2003/proface-gpproex-mcp 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 14 --> 18
    line [15, 17, 17]
```

2026-12-27 15 → 2026-12-31 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bf8b217de452` · [字段定义](../../DATASET.md)*
