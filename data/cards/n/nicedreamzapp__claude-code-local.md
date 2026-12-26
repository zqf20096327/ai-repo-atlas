# nicedreamzapp/claude-code-local

⭐ 3,735 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**用量用完后在本地模型上继续使用 Claude Code 的代理服务器**

该项目提供一个 Python 代理服务器（proxy/server.py），以 Apple MLX（Linux/Windows 上为 llama.cpp）在本地运行开源模型，并直接以 Anthropic Messages API 格式应答 Claude Code，使其无需 API key、不上传数据即可继续工作。附带 keepgoing 命令在达到用量上限后恢复上次会话到本地或免费云模型、单文件终端编码 Agent、Doctor 自检脚本与多个可选附加组件（语音、浏览器、手机）。安装脚本按 Mac 内存自动选型下载模型。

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

- 代理服务器直接讲 Anthropic Messages API，无需中间翻译层
- keepgoing 命令在用量上限后把同一会话续接到本地/免费云模型
- 8 个本地模型在 36 个业务任务上的公开评测，Qwen4 35B-A3B 以 94.3% 分数居首
- 按 Mac 内存档位自动选择模型（8GB 到 96GB+），提供 Doctor 自检脚本

## 适用场景

- Claude Code 5 小时/每周限额到达后在本地模型上继续同一项目
- 无 API key、无云依赖的离线编码环境
- 在 16GB MacBook 等小内存机器上运行本地编码助手

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L50: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L62: - ⚡ **`proxy/server.py`**: the MLX server. Speaks the Anthropic Messages API with streaming, turns each model's own
> L156: - 🍎 A Mac with **Apple Silicon** (M1 or newer). On Linux or Windows, see below

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3520 --> 3754
    line [3539, 3541, 3554, 3561, 3566, 3570, 3578, 3605, 3624, 3630, 3639, 3643, 3645, 3649, 3654, 3658, 3663, 3664, 3666, 3669, 3670, 3692, 3724, 3728, 3731, 3735]
```

2026-11-27 3,539 → 2026-12-26 3,735（+196）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `378bd6ff25c7` · [字段定义](../../DATASET.md)*
