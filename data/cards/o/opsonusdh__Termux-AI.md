# opsonusdh/Termux-AI

⭐ 31 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/opsonusdh/Termux-AI) · 个人维护

**把安卓手机变成可运行 Agent 的 Termux 自治 AI 开发环境**

Termux 上的模块化自治 AI Agent「Orion」，完全在本机运行，通过免费云 LLM API 推理。提供终端聊天循环与工具调用、持久记忆、语音输入输出（Termux-STT / Edge TTS）、直接 Agent 模式与 Supervisor→Worker→Critic 项目任务循环。支持 headless 一次性运行、基于 termux-job-scheduler 的 /cron 定时任务、生命周期 hooks、MCP 服务器管理与 OAuth、GitHub 插件，以及无需前端构建的 Flask 浏览器界面（SSE 流式、会话库、远程 token 鉴权）。依赖 Python 3.10+ 及若干 pip/pkg 包，语音与浏览器工具为可选组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端聊天 + /agent 直接 Agent 模式与 Supervisor→Worker→Critic 项目任务循环
- headless 一次性模式（python core -p）配合 /cron 定时任务与生命周期 hooks
- Flask 浏览器界面：SSE 流式、会话库、token 鉴权与远程访问控制
- MCP 服务器管理（含 OAuth）、插件系统、/undo 文件回退与 /usage token 报表

## 适用场景

- 在安卓手机上用自然语言让 Agent 完成编码、调试与研究任务
- 通过 /cron 定时执行提示词并收集日志
- 在浏览器中管理会话、语音交互与附件
- 接入 MCP 服务器扩展 Agent 的工具能力

## 场景标签

`编码 Agent` `AI 助手` `语音合成` · 领域:编码与开发

## 证据(README 行号)

> L3: A modular, self-correcting autonomous AI agent for Termux. Orion runs entirely on-device, uses free cloud LLM APIs f
> L54: `python core` starts the chat loop. `/agent` enables a persistent direct-agent conversation for coding, debugging, 

## 星数曲线

```mermaid
xychart-beta
    title "opsonusdh/Termux-AI 星数(近 7 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 25 --> 32
    line [26, 27, 28, 29, 30, 31, 31]
```

2026-12-05 26 → 2027-01-02 31（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `7350b15dc238` · [字段定义](../../DATASET.md)*
