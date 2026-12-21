# patil-shubham-dev/AgenticStudio

⭐ 25 · JavaScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/patil-shubham-dev/AgenticStudio) · 个人维护 · 中文 README

**为开发者复刻 Claude Desktop 界面的开源桌面 AI 工作台，可接自有模型核**

以 Electron+React 将 Claude Desktop Code 界面按组件复刻运行的桌面应用，通过宿主层驱动用户自选的模型核（内置 DeepSeek Harness，另支持 Codex/Kimi/Qwen/Gemini 等 OpenAI 兼容端点），无需 Claude 账号，直接向所选服务商付费。保留侧栏、会话、工具行、diff、任务列表、MCP、技能、插件等完整交互。限制：仅支持 Apple Silicon Mac，构建需仓库外的 reference/ 资源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1:1 复刻 Claude Desktop Code 界面，官方组件由生成器切片直接运行
- 可切换模型核：内置 DeepSeek Harness，及任何 OpenAI 兼容端点
- 支持 MCP、skills、plugins、hooks、权限模式、动态工作流
- 数据与设置留在本地，仅对话内容发送给所选服务商

## 适用场景

- 不用 Claude 账号，用自己的 DeepSeek/Kimi/Gemini API key 获得同款桌面编码工作台
- 在桌面端以权限审批方式运行 agent 工具调用与代码 diff
- 为多个模型核配置统一的会话与上下文管理界面

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L16: The official Claude Desktop Code interface, recreated 1:1. Not a look-alike: the components are sliced out of the o
> L20: - **Your AI**: DeepSeek Harness (built in), Codex, Kimi, Qwen, MiniMax, Gemini, OpenCode, ZCode, MiMo, or any OpenA
> L56: You need a Mac with Apple silicon, Node.js 22.19 or newer (`brew install node`) and an API key for your provider (D

## 星数曲线

```mermaid
xychart-beta
    title "patil-shubham-dev/AgenticStudio 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-14", "2026-12-18", "2026-12-21"]
    y-axis "stars" 24 --> 28
    line [27, 26, 25, 25]
```

2026-12-03 27 → 2026-12-21 25（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `df39319fd5db` · [字段定义](../../DATASET.md)*
