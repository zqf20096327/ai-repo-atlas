# rizwan3d/StemCode

⭐ 32 · C# · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/rizwan3d/StemCode) · [官网](https://growbitlabs.com/stemcode) · 个人维护

**本地优先 AI 编码 agent，覆盖桌面/终端/编辑器/CI**

面向真实本地仓库运行的 AI 编码代理，提供桌面应用、Web 界面、CLI、VS Code/Visual Studio/JetBrains 扩展和 CI 自动审查等多种使用面。核心机制包括：审批提示与权限规则控制敏感操作、`.stemcode/` 目录中以可提交文件形式存放命令与项目记忆、被跟踪编辑的撤销/重做、LSP 代码智能、子代理委派、多 provider 配置（订阅登录、API key、OpenAI 兼容端点、本地模型）。发布物附带 SHA256 校验与构建证明。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面/终端/IDE/CI 共用同一 agent，跨工作流一致
- 审批提示、权限规则与 profile 分区实现人工控制
- 项目记忆与斜杠命令存于 .stemcode/ 可提交文件
- 本地语音输入、子代理、tracked edit 撤销/重做

## 适用场景

- 在终端里交互式实现功能并迭代验证改动
- 在 GitHub Actions 等流水线里自动审查 PR
- 在 VS Code/Visual Studio 中就地审查与应用建议
- 用本地模型（Ollama/LM Studio）保持工作区数据不出本机

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  Local AI coding agent for desktop, terminal, editor, and CI workflows.
> L70: - Supports both subscription-style sign-in and API-key or local-model setups.
> L305: The technical guide lives in docs/documentation.md. It covers installation details, first-run onboarding, desktop 

## 星数曲线

```mermaid
xychart-beta
    title "rizwan3d/StemCode 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-22 32 → 2026-12-21 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `adf893dd4749` · [字段定义](../../DATASET.md)*
