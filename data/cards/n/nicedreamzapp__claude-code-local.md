# nicedreamzapp/claude-code-local

⭐ 3,649 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**让 Claude Code 在用量耗尽后接续本地模型继续编程**

本项目是一个本地代理服务器（proxy/server.py），用 Apple MLX（Mac）或 llama.cpp（Linux/Windows）运行开源模型，以 Anthropic Messages API 格式响应 Claude Code，使其无需云模型与 API key 即可工作。附带 keepgoing 命令：退出 Claude Code 后输入 keep going，在同一终端将上次会话迁移到本地或免费云模型继续；还有单文件终端编码 agent（Native Engine）、诊断脚本 doctor、桌面启动器，以及语音、浏览器、手机等可选插件。依赖 Python 3.12 与 Apple Silicon（Mac 路径）。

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

- 本地服务器直接讲 Anthropic API 格式，中间无需翻译层
- keep going 命令将 Claude Code 会话迁移到本地模型续跑
- 按 Mac 内存自动挑选模型（8GB 到 96GB+ 分档）
- doctor 脚本检查核心组件并支持 --fix/--report

## 适用场景

- Claude Code 触发 5 小时/每周用量上限后继续在同一项目工作
- 无 API key、离线环境下使用 Claude Code 编程
- 代码不出本机的隐私场景开发

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L50: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L57:  01. What I built. The glue that makes local models usable inside Claude Code
> L58:  The MLX server. Speaks the Anthropic Messages API with streaming and repairs garbled tool JSON. The Native Engine.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `4dd06cd17786` · [字段定义](../../DATASET.md)*
