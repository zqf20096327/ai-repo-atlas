# gary23w/nl-veil

⭐ 119 · Zig · MIT · 推送 2026-12-07 · [GitHub](https://github.com/gary23w/nl-veil) · [官网](https://veil.garrettstimpson.ca/) · 个人维护

**开源 AI 编程桌面应用：多 agent 并行协作并保留项目记忆**

the Veil 是一个单文件的桌面应用，用 AI 团队协作方式构建软件：任务可拆分给多个专职 agent 在同一工作目录并行完成，且跨会话累积项目记忆与经验证修复的 playbook。内置模型以进程内方式运行下载的 GGUF 文件，也可指向 Ollama 或 OpenAI 兼容端点，或登录 Cloudflare 使用 Workers AI。工具带约 58 个工具，包含 shell、测试、网络、MCP 服务器等。编码工具需要 PATH 上有 Python，部分检查用 Node，缺失时 agent 可自行安装。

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

- swarm 模式将任务拆给多个专职 agent 并行构建并汇总
- 记忆引擎跨会话保留项目知识与经 exit code 验证的修复 playbook
- 单 Zig 二进制内置推理引擎，可下载 12B 模型离线运行
- 约 58 个工具含 shell、OCR、MCP 服务器与工具自生成

## 适用场景

- 在本地离线环境用 AI 完成编码任务
- 让多个 agent 分工并行开发同一项目
- 希望 AI 记住上次会话的测试命令与修改内容
- 通过 Cloudflare 账号使用 Workers AI 并部署 Worker

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: the Veil (nl-veil) is an open-source desktop app for building software with AI. Give it a task,
> L81: **Local inference, with optional cloud connections.** One Zig binary carries the whole thing: the desktop app,
> L105: |**The built-in model**|`the-veil-12b` served in-process from a downloaded GGUF — no external runtime, no key, wor

## 星数曲线

```mermaid
xychart-beta
    title "gary23w/nl-veil 星数(近 17 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 105 --> 120
    line [106, 107, 112, 114, 113, 114, 113, 114, 115, 116, 118, 119, 118, 117, 118, 119, 119]
```

2026-11-08 106 → 2026-12-08 119（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `707c22385540` · [字段定义](../../DATASET.md)*
