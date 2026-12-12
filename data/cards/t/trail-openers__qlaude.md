# trail-openers/qlaude

⭐ 3 · Shell · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/trail-openers/qlaude) · 组织维护

**一键配置启动器：用自己的模型服务器运行 Claude Code**

qlaude 是一个 POSIX sh 单脚本启动器，用于将 Claude Code（Anthropic 的终端编码 agent）接入用户自己的模型服务器。安装脚本一次性下载两个文件并校验 SHA256，随后通过五个设置问题（endpoint、token、模型、上下文、推理强度）完成引导配置，配置存于 0600 权限的本地文件；内置 qlaude doctor 自检五项连接条件，启动时自动导出 Claude Code 所需环境变量。仅支持 Linux 与 macOS。需要用户自备已在运行的模型服务器（如 vLLM）或提供 Anthropic 兼容端点的托管服务商，本仓库不代为运行服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个 POSIX sh 脚本，curl 粘贴安装，仅写入两个 0600 权限文件
- 五问引导式 setup 面试与 qlaude doctor 五项自检
- 启动时自动导出全部所需环境变量，token 不回显、不进命令行参数
- 支持 CI/脚本模式：installer 仅安装，token 经 stdin 显式配置

## 适用场景

- 用自己的 vLLM 或托管端点替代 Anthropic 订阅来运行 Claude Code
- 在无 GPU、无自有服务器的机器上通过 Anthropic 兼容托管商试用 Claude Code
- 在 CI 中通过 secret store 经 stdin 注入 token 做无人值守配置

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L35: `qlaude` is the launcher this repo ships: a single POSIX-sh script
> L39: `qlaude doctor`, and launches Claude Code with every setting wired for
> L21: The reference server is vLLM, the open-source

## 星数曲线

```mermaid
xychart-beta
    title "trail-openers/qlaude 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `e23da6b4f541` · [字段定义](../../DATASET.md)*
