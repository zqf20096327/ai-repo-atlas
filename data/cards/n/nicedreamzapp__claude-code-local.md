# nicedreamzapp/claude-code-local

⭐ 3,663 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**Claude Code 用量耗尽后切换本地模型继续工作的代理服务器**

一个 Python 服务器（proxy/server.py），通过 Apple MLX（Mac）或 llama.cpp（Linux/Windows）在本机运行开源模型，以 Anthropic Messages API 格式（含流式与工具调用 JSON 修复）响应 Claude Code，使其在无云端模型、无 API key 的条件下继续工作。安装脚本按机器内存自动选模型，提供 keep going 命令在同一终端恢复上一次对话，可从免费云模型或本地模型菜单中选择；另含单文件终端编码 Agent、诊断脚本与桌面启动器，附语音、浏览器、手机等可选附加组件。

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

- 服务器直接说 Anthropic API 格式，中间无需翻译层
- keep going 命令在同一终端恢复上一次 Claude Code 对话
- 按内存自动选模型，8GB 起可运行
- 8 个本地模型、36 个业务任务的公开评测（Qwen4 35B-A3B 得分 94.3%）

## 适用场景

- Claude 订阅用量到限时在本地模型上继续同一项目
- 无网络或注重隐私环境下离线使用 Claude Code 工作流
- 在 16GB MacBook 上以小模型跑编码任务

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L50: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L57:  01. What I built. The glue that makes local models usable inside Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 3500 --> 3677
    line [3514, 3520, 3522, 3524, 3525, 3528, 3531, 3536, 3539, 3541, 3554, 3561, 3566, 3570, 3578, 3605, 3624, 3630, 3639, 3643, 3645, 3649, 3654, 3658, 3663]
```

2026-11-17 3,514 → 2026-12-16 3,663（+149）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `ac257f986c58` · [字段定义](../../DATASET.md)*
