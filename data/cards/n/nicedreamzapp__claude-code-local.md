# nicedreamzapp/claude-code-local

⭐ 3,654 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**让 Claude Code 在本地模型上继续运行的本地服务与续接工具**

用 Python 服务器（proxy/server.py）以 Apple MLX（Linux/Windows 用 llama.cpp）在本机运行开源模型，直接以 Anthropic Messages API 格式响应 Claude Code，含流式输出、各家模型工具调用格式转换与 JSON 修复、跨回合提示缓存复用。配套 keepgoing 命令在使用额度耗尽后于同一终端续接上一次 Claude Code 对话（本地或 OpenRouter 免费云端模型），另有单文件终端编码 Agent 与诊断脚本。要求 Apple Silicon 或对应平台的 llama.cpp，安装脚本按内存选模型。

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

- proxy/server.py 直接说 Anthropic Messages API，无需中间翻译层
- 工具调用格式转换（Gemma 4/Qwen/Llama JSON）与 garbled JSON 修复
- keepgoing 命令在同一终端续接上一次 Claude Code 对话
- 按 Mac 内存自动选模型（8GB 起，16GB 可用）

## 适用场景

- Claude Code 使用额度耗尽后在本地模型上继续当前任务
- 无 API key、离线环境下运行 Claude Code 编码流程
- 同一项目内切换本地与免费云端模型续写对话

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L50: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L57:  01. What I built. The glue that makes local models usable inside Claude Code
> L146: **The trick:** Claude Code speaks one language (Anthropic's), and local AI servers usually speak

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 24 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 3496 --> 3668
    line [3510, 3514, 3520, 3522, 3524, 3525, 3528, 3531, 3536, 3539, 3541, 3554, 3561, 3566, 3570, 3578, 3605, 3624, 3630, 3639, 3643, 3645, 3649, 3654]
```

2026-11-15 3,510 → 2026-12-14 3,654（+144）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `823c8aca64c3` · [字段定义](../../DATASET.md)*
