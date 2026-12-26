# localixai/localix-cli

⭐ 455 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/localixai/localix-cli) · [官网](https://localix.ai/cli) · 组织维护 · 中文 README

**终端/编辑器/CI 用的单二进制编码 agent，跑任意模型**

Localix CLI（llx）是一个以单个 Rust 二进制发行的编码 agent，覆盖终端会话、编辑器接入与 CI 三种场景。核心机制是模型在循环中调用五个工具（bash、apply_patch、ask、agents、jobs），通过 shell 读取与执行检查、以补丁方式修改文件；默认在 OS 沙箱中无网络运行命令，Windows 无沙箱则逐条询问。通过 ACP 协议接入 Zed/VS Code/Neovim 等编辑器，提供 GitHub Action 与容器镜像用于 PR/MR 评审、@llx 回复与 issue 分诊，并从命令环境中剥离模型密钥。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Rust 二进制（3.8 MB），无后台守护进程，每个 agent 为同进程线程
- 五工具循环：bash、apply_patch、ask、agents、jobs
- 默认 OS 沙箱无网络执行，Windows 逐命令询问
- ACP v1/v2 客户端直连，GitHub Action 与 ghcr 镜像用于 CI 评审

## 适用场景

- 在终端里让模型修复失败测试并生成补丁
- CI 中自动评审 PR/MR、解释失败构建
- 在 Zed/VS Code/Neovim 中通过 ACP 调用编码 agent
- 本地模型（Ollama/LM Studio）无需 API key 即可使用

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A lightweight, high-performance coding agent for your terminal, editor and CI
> L8:  It runs any model you pick, in your terminal, in Zed or VS Code over ACP, or in CI to review pull and merge request
> L67: llx is a model in a loop over five tools: `bash`, `apply_patch`, `ask`, `agents` and `jobs`. It reads, searches and

## 星数曲线

```mermaid
xychart-beta
    title "localixai/localix-cli 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 361 --> 463
    line [369, 370, 371, 372, 373, 427, 432, 434, 443, 455]
```

2026-11-27 369 → 2026-12-26 455（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `39284806f188` · [字段定义](../../DATASET.md)*
