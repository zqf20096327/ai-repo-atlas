# gary23w/nl-veil

⭐ 118 · Zig · MIT · 推送 2026-11-30 · [GitHub](https://github.com/gary23w/nl-veil) · [官网](https://veil.garrettstimpson.ca/) · 个人维护

**给开发者的多 agent 编码桌面应用，带持久项目记忆**

the Veil 是开源桌面应用，用 AI 团队协作完成编码任务：可将工作拆分给多个专职 agent 并行构建，再合并为单一答案。核心机制是记忆引擎，累积对代码与偏好的认知，保存经实际命令验证的修复 playbook，跨会话延续。单个 Zig 二进制内置桌面端、服务端、推理引擎与记忆引擎，可自动下载 12B GGUF 模型离线运行，也可指向 Ollama 或 OpenAI 兼容端点。工具链依赖 Python（部分检查用 Node），缺失时 agent 可自行安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- swarm 模式将任务拆给多个专职 agent 并行构建并合并结果
- 记忆引擎跨会话保存已验证的修复 playbook 与项目认知
- 单个 Zig 二进制内置推理引擎，可下载 12B GGUF 离线运行
- 约 58 个工具：文件、shell、测试、网络爬取、OCR、MCP 服务器等

## 适用场景

- 让多个 AI agent 并行协作修改我的项目代码
- 让编码助手记住我项目的测试命令和上次改动
- 离线环境下用本地模型做 AI 编码

## 场景标签

`编码 Agent` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: the Veil (nl-veil) is an open-source desktop app for building software with AI. Give it a task,
> L11: into your next session. Use the built-in model, Ollama, or an OpenAI-compatible endpoint.
> L81: **Local inference, with optional cloud connections.** One Zig binary carries the whole thing: the desktop app,
> L105: |**The built-in model**|`the-veil-12b` served in-process from a downloaded GGUF — no external runtime, no key, wor

## 星数曲线

```mermaid
xychart-beta
    title "gary23w/nl-veil 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 101 --> 120
    line [103, 102, 106, 107, 112, 114, 113, 114, 113, 114, 115, 116, 118, 119, 118, 117, 118]
```

2026-11-02 103 → 2026-12-05 118（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `5c2ca8916257` · [字段定义](../../DATASET.md)*
