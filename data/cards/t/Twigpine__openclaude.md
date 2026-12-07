# Twigpine/openclaude

⭐ 34,672 · TypeScript · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/Twigpine/openclaude) · [官网](https://openclaude.twigpine.com) · 组织维护

**面向多模型后端的终端 coding-agent CLI**

开源的 coding-agent 命令行工具，可在云 API 与本地模型后端之间保持统一的终端工作流：提示、工具调用、子代理、MCP、斜杠命令与流式输出。支持 OpenAI 兼容 API、Gemini、GitHub Models、Codex OAuth、Ollama、Atomic Chat 等后端，通过 /provider 进行引导式配置并保存凭证档案。基于 npm 安装，运行需 Node.js ≥24.22.1（源码构建需 Bun），附 VS Code 扩展；后台会话为本地子进程，不启动守护进程或网络服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 3.3 天,年发版 45,160 位贡献者
- 涨星:近 1 天 **+33**(自 20261016 起算)
- 安装:npm 包 `@twigpine/openclaude` 月下载 1,322
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 一个 CLI 接入云 API 与本地模型后端，无需逐厂商工具
- 内置 bash、文件工具、grep、glob、agents、tasks、MCP 与 web 工具
- 会话恢复/分叉、会话管理及后台会话（--bg/agents/ps/logs/wait）
- 配套 VS Code 扩展与 Arch Linux AUR 社区包

## 适用场景

- 在终端用同一套工作流切换云端 API 和本地 Ollama 模型
- 通过 /provider 保存多家服务商配置档案
- 用后台会话在 CI 或脚本中运行长任务并等待结果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: OpenClaude is an open-source coding-agent CLI for cloud and local model providers.
> L9: Use OpenAI-compatible APIs, Gemini, GitHub Models, Codex OAuth, Codex, Ollama, Atomic Chat, and other supported back
> L101: - One CLI across cloud APIs and local model backends — no per-provider tooling

## 星数曲线

```mermaid
xychart-beta
    title "Twigpine/openclaude 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 34075 --> 34726
    line [34129, 34308, 34316, 34335, 34347, 34360, 34375, 34382, 34398, 34405, 34420, 34425, 34452, 34475, 34485, 34500, 34538, 34550, 34561, 34568, 34590, 34607, 34627, 34652, 34658, 34666, 34672]
```

2026-11-07 34,129 → 2026-12-07 34,672（+543）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `eb0925d19731` · [字段定义](../../DATASET.md)*
