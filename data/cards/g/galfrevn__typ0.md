# galfrevn/typ0

⭐ 51 · C · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/galfrevn/typ0) · [官网](https://typ0.sh) · 个人维护

**面向终端开发者的单文件轻量 CLI 编码 agent**

typ0 是一个运行于终端的编码 agent，单文件体积 299 KB，读取项目、编辑文件、执行命令并检查自身工作，用 Blood 语言与少量 C 编写。首启列出可用模型来源并经 /connect 或 login 命令接入，支持 ChatGPT 订阅免 key 登录。提供 /undo 撤销、macOS/Linux 6.2+ 上的命令写限制沙箱、auto/ask/full 三种确认模式，兼容 AGENTS.md、skills、MCP 服务器与 Agent Client Protocol 编辑器。README 声明项目尚处早期，建议在版本控制下使用。安装提供 curl 脚本（macOS 15+/Linux x86_64、arm64）与源码构建路径（需 Blood 0.0.20 与 LLVM 23）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单文件 299 KB，内存占用 2.0 MB 起，首帧 4.8 ms
- 支持沙箱限制命令写入范围，/undo 撤销一轮改动
- 接入多家云模型与本地运行时，含 ChatGPT 订阅免 key 登录
- 兼容 AGENTS.md、skills、MCP 与 Agent Client Protocol

## 适用场景

- 在终端里让 agent 读代码、改文件、跑命令完成开发任务
- 为 staged diff 生成提交信息或 pull request 描述
- 用管道把 git diff 等输出交给 agent 分析风险

## 场景标签

`编码 Agent` `AI 写作` · 领域:编码与开发

## 证据(README 行号)

> L3: typ0 is a coding agent for your terminal. It reads your project, edits files, runs commands and checks its work, in 
> L21: The first start shows whose models you can use: the Vercel AI Gateway, OpenAI, Anthropic, Google, xAI, DeepSeek, Mi

## 星数曲线

```mermaid
xychart-beta
    title "galfrevn/typ0 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 45 --> 52
    line [46, 51]
```

2026-12-26 46 → 2026-12-27 51（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0e26a342d416` · [字段定义](../../DATASET.md)*
