# Lukiloke/harnais

⭐ 6 · Python · 推送 2026-12-06 · [GitHub](https://github.com/Lukiloke/harnais) · 个人维护

**终端 AI 编码 Agent：对话驱动 shell 工具循环与子代理**

约 3,200 行 Python 从零实现、无框架依赖的极简终端 AI 编码代理：用户与 OpenAI 兼容模型对话，代理对 shell 执行工具循环，可派生后台子代理，并通过权限系统在执行危险操作前询问。提供交互式 TUI、无头模式、思考预算调节、会话自动保存与恢复、斜杠命令补全；工具轮次预算按进度自适应延长。安装方式为 venv + requirements.txt 源码运行，或从 Releases 获取 Linux/macOS/Windows 单文件二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话驱动的 shell 工具循环，危险操作前询问
- 三档权限模式（allow/excluded/override），子代理独立权限
- 进度感知的工具轮次预算，最多延长至基准 3 倍
- 单文件二进制发布，覆盖 Linux x86_64、macOS arm64、Windows x86_64

## 适用场景

- 在终端中让 AI 代理执行编码与 shell 任务
- 逆向工程等需要多轮工具调用的深度工作
- 需要精细权限控制的自动化命令执行环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A minimal terminal AI coding agent ; ~3,200 lines of Python, no framework. You talk to an OpenAI-compatible model; i
> L8: - Bash command usage

## 星数曲线

```mermaid
xychart-beta
    title "Lukiloke/harnais 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 7
    line [3, 4, 6, 6]
```

2026-12-06 3 → 2026-12-12 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `03d6f8c95b4b` · [字段定义](../../DATASET.md)*
