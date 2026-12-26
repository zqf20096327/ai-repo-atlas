# Corsinvest/cv4vs-agents

⭐ 19 · C# · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Corsinvest/cv4vs-agents) · [官网](https://marketplace.visualstudio.com/items?itemName=Corsinvest.cv4vs-agents) · 组织维护

**在 Visual Studio 内使用 Claude Code 的 IDE 扩展**

Visual Studio 2022/2026 扩展，将 Claude Code CLI 嵌入 IDE：提供富聊天面板与交互终端两个窗格，通过 MCP 暴露 86 个 IDE 工具（导航、重命名、诊断、构建、测试、调试器）给 agent。不打包 CLI 二进制，驱动系统安装的 claude.exe 并以 feature-detection 处理版本差异。采用按需加载设计，会话与窗格仅在首次使用时启动；会话文件与 CLI/VS Code 共享。支持语音输入输出、子 agent 面板、用量状态栏与本地分析页。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 86 个 MCP 工具将 VS 编辑器、解决方案、调试器暴露给 agent
- 双窗格设计：WebView2 聊天 + ConPTY 真实终端，共享同一会话存储
- 支持任意 Anthropic 兼容提供商，按窗格注入环境变量
- 懒加载设计：会话与服务仅在首次使用时启动，无遥测

## 适用场景

- 在 Visual Studio 内与代码库对话式编码而无需切换窗口
- 断点异常时让 agent 直接读取实时堆栈与局部变量分析
- 让 agent 执行重命名、构建、测试等 IDE 操作
- 通过环境变量接入非 Anthropic 的兼容模型服务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: A Visual Studio 2022 / 2026 extension that brings the **Claude Code** CLI inside the IDE: a rich
> L89: - **86 MCP tools**: Visual Studio's own navigation, references, rename,

## 星数曲线

```mermaid
xychart-beta
    title "Corsinvest/cv4vs-agents 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-26"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-27 18 → 2026-12-26 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `7eb663d0b8e9` · [字段定义](../../DATASET.md)*
