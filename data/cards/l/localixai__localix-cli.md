# localixai/localix-cli

⭐ 372 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/localixai/localix-cli) · [官网](https://cli.localix.ai) · 组织维护

**终端/编辑器/CI 通用的轻量编码 agent（单一 Rust 二进制）**

以不到 4 MB 的单一 Rust 二进制提供的编码 agent：在终端以循环方式调用五个工具（bash、apply_patch、ask、agents、jobs）读取、检索、执行检查并用补丁修改文件；通过 ACP 协议接入 Zed、VS Code 等编辑器；以 `llx exec` 形式在 CI 中执行有界任务并提供 JSON Schema 输出与退出码；支持 ChatGPT 登录、OpenRouter、自有 key 或本地模型。默认在系统沙箱中运行命令，仅写入项目目录且不开放网络。README 中含与其自身基准脚本（benchmark/）对比 Claude Code 的测量数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Rust 二进制（<4 MB），支持终端、编辑器（ACP v1/v2）与 CI 三种运行方式
- 可接入 200+ 供应商的 1,000+ 模型，或使用本机模型（Ollama、LM Studio）
- 默认沙箱：命令仅写入项目目录、不开放网络，越界操作需确认
- 插件机制支持 skills、MCP servers（stdio 与 streamable-http）与 hooks

## 适用场景

- 在终端里让 agent 修复失败测试、生成补丁并运行项目检查
- 把编码任务作为 CI 步骤运行（GitHub Actions / GitLab runner）
- 在 Zed 或 VS Code 中通过 ACP 连接本地 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A lightweight coding agent for your terminal, editor and CI
> L73: llx is a model in a loop over five tools: `bash`, `apply_patch`, `ask`, `agents` and `jobs`. It reads, searches and
> L76: - **Any model.** 1,000+ models from 200+ providers, and the ones on your own machine; `/model` lists every one you 

## 星数曲线

```mermaid
xychart-beta
    title "localixai/localix-cli 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-17"]
    y-axis "stars" 367 --> 373
    line [368, 369, 368, 369, 370, 371, 372, 372]
```

2026-11-18 368 → 2026-12-17 372（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5759b87b5c46` · [字段定义](../../DATASET.md)*
