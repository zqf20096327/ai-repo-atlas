# xibe-ai/xibe

⭐ 581 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/xibe-ai/xibe) · [官网](https://xibe.ai) · 组织维护

**终端里的 AI 编程 agent 运行框架：接任意模型辅助写代码**

用 C++ 编写、以单个静态二进制分发的终端 agent harness：模型决定做什么，harness 负责工具调用、沙箱执行、上下文管理与模型路由。用户在项目目录运行 xibe，通过已有订阅（Claude Pro/Max、ChatGPT、GitHub Copilot、Kimi）、API key 或本地 Ollama 接入模型，agent 计划、读写代码、运行测试并修改仓库。默认沙箱隔离 shell 命令并屏蔽凭据文件；本地检索引擎减少上下文体积。安装脚本提供预编译二进制，源码构建需 C++26 工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个静态二进制，启动约 47 ms，无需 Node/Python/Electron
- 接入已有订阅（Claude Pro/Max、ChatGPT、Copilot、Kimi）、十余家 API key 供应商与本地 Ollama
- 默认沙箱（seccomp/Landlock/cgroups、seatbelt、AppContainer）并屏蔽凭据文件
- 提供 CLI 工具集（read/edit/apply_patch/grep/repo_map/git/test 等）并可作为 MCP server 运行

## 适用场景

- 在终端里让 agent 修复失败测试并复查改动
- 复用已有的 Claude/ChatGPT/Copilot 订阅做代码助手
- 在内网无外网的机器上经 SSH 中继运行 agent
- 在脚本与 CI 中以 `xibe run` 执行单条提示

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L35: The model decides what to do; the **harness** is everything around it: the tools it can call, the
> L37: you steer it from. xibe is that harness, written in C++26 and shipped as a single static binary.
> L43:  a local model through Ollama. Switch mid-thread with `^P` and `^/`.

## 星数曲线

```mermaid
xychart-beta
    title "xibe-ai/xibe 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 564 --> 583
    line [565, 567, 569, 570, 576, 579, 580, 582, 581]
```

2026-12-16 565 → 2026-12-25 581（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `015c34e4d476` · [字段定义](../../DATASET.md)*
