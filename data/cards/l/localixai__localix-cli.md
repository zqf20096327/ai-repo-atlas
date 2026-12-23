# localixai/localix-cli

⭐ 432 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/localixai/localix-cli) · [官网](https://cli.localix.ai) · 组织维护

**终端/编辑器/CI 通用的轻量 Rust 编码 agent CLI**

以单个 Rust 二进制（<4 MB）发行的编码 agent，可在终端运行，也可通过 ACP 接入 Zed/VS Code，或在 CI 中做 PR/MR 审查。内置五个工具（bash、apply_patch、ask、agents、jobs），默认沙箱运行且无网络；模型可经 ChatGPT 登录、OpenRouter 或自配 key 使用 models.dev 目录，也支持 Ollama/LM Studio/llama-server 等本地服务。提供 GitHub Action、容器镜像与 Claude Code 插件。目前仅支持 macOS 和 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制 <4 MB，可在终端、编辑器（ACP）与 CI 中运行
- 默认 OS 沙箱执行命令，CI 中剥离模型 key
- 支持 models.dev 目录 provider、OpenRouter 与 Ollama/LM Studio/llama-server 本地服务
- 最多六个并行 agent 线程与八个并行会话

## 适用场景

- 在终端内让 agent 修复失败的测试或完成编码任务
- 在 CI 中自动审查 PR/MR、回复 @llx、生成 release notes
- 通过 Zed 或 VS Code 等 ACP 客户端在编辑器内使用编码 agent
- 其他编码 agent 把读取类子任务卸载给 llx 执行

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A lightweight, high-performance coding agent for your terminal, editor and CI
> L44: Run `/login` for a ChatGPT sign-in, OpenRouter, or a compatible provider from the `models.dev` catalog (local serve
> L60: - **Where it runs:** GitHub Action `localixai/localix-cli@v0`, image `ghcr.io/localixai/localix-cli` (Linux x86_64 

## 星数曲线

```mermaid
xychart-beta
    title "localixai/localix-cli 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 363 --> 438
    line [369, 370, 371, 372, 373, 427, 432]
```

2026-11-24 369 → 2026-12-23 432（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e96a579542ef` · [字段定义](../../DATASET.md)*
