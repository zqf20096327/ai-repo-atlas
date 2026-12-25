# AntigmaLabs/ante

⭐ 2,513 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/AntigmaLabs/ante) · [官网](https://ante.run) · 组织维护

**本地优先的终端编程 agent 运行时：单二进制接任意模型**

Antigma Labs 发布的 Rust 编写的 agent harness，约 15 MB 单二进制、无运行时依赖。以 CLI 形式在终端、CI、IDE（ACP）、Slack/Discord（Gateway）中运行编码 agent；支持接入 Anthropic/OpenAI/Gemini/DeepSeek 等云 API 或内置本地推理引擎加载 GGUF 模型离线运行。机制上通过 settings profile 定义系统提示词、工具集与权限，提供 JSONL 无头模式、会话恢复、工具作用域限制，并可用 /term 编排 Claude Code、Codex 等其他 agent 会话。macOS/Linux 经安装脚本部署，Windows 需 WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Rust 二进制（~15 MB），内置 grep/git 等原语，零运行时依赖
- 内置本地推理引擎，加载 GGUF 模型可在无 API key、无网络下运行
- settings profile 可替换系统提示词、工具集、权限与记忆
- JSONL 无头/守护进程模式、ACP、SDK 与 llms.txt 供程序化调用

## 适用场景

- 离线或本地模型环境下运行终端编码 agent
- 在 CI 或脚本中以 JSONL 方式程序化调用 agent
- 让多个 agent（Claude Code、Codex 等）在共享终端中协作对比
- 处理敏感文件时将任务委派给本地模型不上传远程 API

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L5: **A ghost in your shell.** One ~15 MB Rust binary from Antigma Labs with zero runtime dependencies, built to get the
> L21: > **Build on any layer:** profiles & skills to shape the whole agent · `ante-sdk` to drive the runtime from your ow
> L68: Ante is hand-written Rust (~15 MB compressed download, 34.1 MiB unpacked) with heavy primitives like customized `Gr

## 星数曲线

```mermaid
xychart-beta
    title "AntigmaLabs/ante 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2005 --> 2559
    line [2051, 2052, 2053, 2055, 2057, 2058, 2059, 2068, 2106, 2119, 2176, 2191, 2223, 2250, 2269, 2247, 2262, 2302, 2344, 2377, 2414, 2446, 2467, 2489, 2513]
```

2026-11-26 2,051 → 2026-12-25 2,513（+462）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5f5acf08c373` · [字段定义](../../DATASET.md)*
