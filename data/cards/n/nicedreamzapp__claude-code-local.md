# nicedreamzapp/claude-code-local

⭐ 3,645 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**让 Claude Code 用户在用量耗尽后免费离线用本地模型继续工作**

围绕 Claude Code 的本地模型接入层：一个 Python 服务器（proxy/server.py）在 Apple Silicon 上用 MLX（Linux/Windows 用 llama.cpp）运行开源模型，直接以 Anthropic Messages API 格式响应 Claude Code，无需翻译中间层，无需 API key。提供安装脚本按 Mac 内存自动选择模型，`keep going` 命令在同一终端续接被用量上限中断的对话，可切换本地或 OpenRouter 免费云端模型；另附终端编码 agent、诊断工具与语音/浏览器/手机等可选附加组件。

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

- 服务器直接讲 Anthropic Messages API，无需中间翻译层
- 按 Mac 内存自动选型（8GB–96GB+ 分档），16GB MacBook 可运行
- keep going 续接 Claude Code 对话到本地或免费云模型
- 工具调用格式转换与损坏 JSON 修复、prompt cache 跨轮复用

## 适用场景

- Claude 用量上限或额度不足时离线继续编码任务
- 企业/学校内代码不出本机的本地 AI 编码环境
- 同一项目在 Claude 与本地模型间无缝切换

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L50: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L57:  01. What I built. The glue that makes local models usable inside Claude Code
> L62: - ⚡ **`proxy/server.py`**: the MLX server. Speaks the Anthropic Messages API with streaming, turns each model's own

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 24 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 3485 --> 3659
    line [3499, 3501, 3510, 3514, 3520, 3522, 3524, 3525, 3528, 3531, 3536, 3539, 3541, 3554, 3561, 3566, 3570, 3578, 3605, 3624, 3630, 3639, 3643, 3645]
```

2026-11-13 3,499 → 2026-12-12 3,645（+146）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `7c49732d558a` · [字段定义](../../DATASET.md)*
