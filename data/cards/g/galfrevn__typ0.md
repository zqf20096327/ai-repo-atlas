# galfrevn/typ0

⭐ 82 · C · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/galfrevn/typ0) · [官网](https://typ0.sh) · 个人维护

**终端编码 agent CLI：探索代码、并行试修复、审查后再提交**

面向开发者的终端编码 agent，支持探索代码库、并行运行多个 agent 修复同一失败测试、用 /review 让 agent 相互找 bug 与反驳、以 /check 挂接测试命令自动修复失败项。通过环境变量 API key、Ollama/LM Studio 本地模型或 ChatGPT 订阅登录接入模型。提供 /diff、撤销/重做、成本上限与 /sandbox 权限控制。0.3 MB 可执行文件，官方脚本安装至 ~/.local/bin；源码构建需 Blood 0.0.26 与 LLVM 23；README 标注为实验性，Windows 与 Android 默认无沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- race 模式在项目副本中并行尝试修复并审查首个通过的补丁
- 支持 Ollama/LM Studio 本地模型与 ChatGPT 订阅浏览器登录
- /check 挂接测试命令、失败自动修复（最多三次），/cost 可设费用上限
- 集成 ACP 客户端、GitHub Actions、AGENTS.md 规则与 MCP 服务器

## 适用场景

- 在终端里让 agent 探索和解释陌生代码库
- 对失败测试并行生成多个修复并挑选通过者
- 自动生成提交信息与更新 GitHub PR
- 无网络或本地环境下用 Ollama 运行编码 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  A lightweight, open-source coding agent for your terminal.
> L46: Use `/connect` to switch providers or run a local model with Ollama or LM Studio. With a ChatGPT subscription, run 
> L79: - **Editors and automation.** Connect an ACP client, write a script or run the agent in GitHub Actions.

## 星数曲线

```mermaid
xychart-beta
    title "galfrevn/typ0 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 44 --> 77
    line [46, 51, 54, 63, 72, 75, 75]
```

2026-12-26 46 → 2027-01-02 75（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5dff013fb364` · [字段定义](../../DATASET.md)*
