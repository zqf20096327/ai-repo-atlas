# zmy15/DeepSeek-for-VisualStudio

⭐ 162 · C# · MIT · 推送 2026-12-25 · [GitHub](https://github.com/zmy15/DeepSeek-for-VisualStudio) · [官网](https://marketplace.visualstudio.com/items?itemName=zmy15.DS4-VS) · 个人维护 · 中文 README

**面向 Visual Studio 用户的 DeepSeek 编码助手扩展**

VSIX 扩展形式，将对话问答、内联代码补全、逐块可审阅 diff 编辑与多 Agent 自主编码整合进 Visual Studio 2022/2026 IDE。五个专职 Agent（Ask/Explore/Plan/Edit/Build）互相交接任务，内置 30 个工具并支持 MCP 工具，可在审批模型下读取解决方案、修改文件、运行构建测试与 Git 操作。默认使用 DeepSeek 官方 API，亦可配置任意 OpenAI 兼容端点（含 Anthropic Messages 等三种线协议）。仅支持 Windows x64 与 .NET 桌面工作负载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个 Agent 分工协作：问答、代码库研究、计划、编辑、构建修复
- 30 个内置工具加 MCP 工具，读写边界在运行时强制执行
- 内联补全（ghost text）与 Ctrl+I 自然语言内联编辑
- 双语 UI 含 2100+ 本地化字符串，支持 PaddleOCR 或 Windows 内置 OCR

## 适用场景

- 在 Visual Studio 中对话式解释与修改代码
- 让 Agent 自主完成多文件改动的规划与实施
- 自定义 OpenAI 兼容端点接入自有模型服务

## 场景标签

`多智能体` `代码生成` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L21: **DeepSeek Chat for Visual Studio** is a VSIX extension that brings a full agentic coding assistant into the
> L103: **Agentic** — five specialised agents (Ask / Explore / Plan / Edit / Build) that hand work off to each other;
> L134: The default provider requires a DeepSeek API key (platform.deepseek.com);

## 星数曲线

```mermaid
xychart-beta
    title "zmy15/DeepSeek-for-VisualStudio 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 146 --> 163
    line [147, 148, 153, 154, 155, 156, 157, 159, 160, 162, 161, 162, 162]
```

2026-11-27 147 → 2026-12-26 162（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `376b9cfb0fce` · [字段定义](../../DATASET.md)*
