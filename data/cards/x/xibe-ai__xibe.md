# xibe-ai/xibe

⭐ 579 · C++ · MIT · 推送 2026-12-21 · [GitHub](https://github.com/xibe-ai/xibe) · [官网](https://xibe.ai) · 组织维护

**终端里的 AI 结对编程代理：单二进制、任意模型**

用 C++26 编写的终端 agent harness，以单个静态二进制分发（约 23 MB，声称 47 ms 启动）。围绕模型提供工具调用、沙箱（seccomp/Landlock/AppContainer 等）、上下文管理、模型路由与 TUI 界面。支持用已有订阅（Claude Pro/Max、ChatGPT、GitHub Copilot、Kimi）或 API key 接入十余家服务商，也可经 Ollama 或任意 OpenAI 兼容端点跑本地模型。提供 ACP/MCP 集成、脚本与 CI 模式、SSH 中继的离线机器模式；MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个静态二进制，无 Node/Python/Electron 依赖
- 多服务商接入：订阅登录、API key、Ollama 本地模型，线程内热切换
- 默认沙箱：凭据文件掩码、文件工具限制在 workspace、网络代理拦截
- 本地检索引擎做代码搜索，支持 Claude Code 格式的 Agent Skills 与 MCP

## 适用场景

- 在终端里让 AI 代理修复失败测试、编辑与审阅代码
- 复用已有的 Claude/ChatGPT/Copilot/Kimi 订阅进行编程辅助
- 在无外网的机器上经 SSH 中继运行编码代理
- 在脚本和 CI 中以只读无网络模式运行代理任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **An agent harness for your terminal.** Ready to type in 47 ms, 21 MB of memory while idle.
> L35: The model decides what to do; the **harness** is everything around it: the tools it can call, the
> L41: - **Any model.** Sign in with the Claude Pro/Max, ChatGPT, GitHub Copilot or Kimi plan you already

## 星数曲线

```mermaid
xychart-beta
    title "xibe-ai/xibe 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 564 --> 580
    line [565, 567, 569, 570, 576, 579]
```

2026-12-16 565 → 2026-12-22 579（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `91f7fe427e75` · [字段定义](../../DATASET.md)*
