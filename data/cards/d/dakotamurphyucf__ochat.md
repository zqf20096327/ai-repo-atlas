# dakotamurphyucf/ochat

⭐ 31 · OCaml · MIT · 推送 2026-12-06 · [GitHub](https://github.com/dakotamurphyucf/ochat) · [官网](https://ochatlabs.com) · 个人维护

**开发者用 OCaml 编写的文本文件定义与运行 LLM agent 工具包**

Ochat 让用户以文本文件（ChatMD 格式）定义 AI agent——包含指令、工具声明与模型配置——并在项目中运行；文件可编辑、共享并纳入版本控制。内置文件读写、网页摄取、文档搜索、图片加载、提示词改进等工具，支持把其他 agent 声明为专家工具、用可选的 ChatML 脚本控制多轮工作流与后台任务。以本地终端 TUI、headless 脚本或后台服务方式运行。安装需从源码构建（OCaml 5.3.0/opam/Node.js/Dune），需 OpenAI API key，模型调用产生提供商费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 ChatMD 文本文件定义 agent，可版本控制与共享
- 内置 read_file/apply_patch 等工具与 MCP 集成入口
- 可将其他 ChatMD 文件作为专家 agent 工具调用
- 可选 ChatML 脚本控制事件、后续工作与多 agent 协调

## 适用场景

- 在陌生代码库中让 agent 读取文件并解释项目结构
- 让 agent 按团队规范做代码审查与文档修改
- 用多个专家 agent 组成可复用的开发助手工作流

## 场景标签

`Agent 框架` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L7: Ochat lets you define an AI agent in a text file and run it against your project.
> L25: Ochat is written in OCaml, but you do not need to write OCaml to create and use
> L82: You'll need an OCaml/opam installation, this repository checked out locally,

## 星数曲线

```mermaid
xychart-beta
    title "dakotamurphyucf/ochat 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-11 31 → 2026-12-10 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f507fa18e385` · [字段定义](../../DATASET.md)*
