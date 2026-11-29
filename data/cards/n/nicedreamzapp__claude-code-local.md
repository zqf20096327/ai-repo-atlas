# nicedreamzapp/claude-code-local

⭐ 3,554 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**让 Claude Code 在本地模型上继续运行的代理服务器**

一个 Python 代理服务器（proxy/server.py），用 Apple MLX（Mac）/llama.cpp（Linux/Windows）在本地运行开源模型，并以 Anthropic Messages API 格式响应 Claude Code，使其在用量限额用尽后无需 API key 继续工作。附带 bin/keepgoing 恢复最近会话、Native Engine 终端编码 agent、按内存自动选型的 setup 脚本及 doctor 诊断工具。要求 Apple Silicon（Mac）或对应硬件，最小可在 8 GB 内存机器运行。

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

- MLX 服务器直接讲 Anthropic Messages API 并支持流式与工具 JSON 修复
- keepgoing 命令在本地或免费云模型上续接上次 Claude Code 会话
- 按 Mac 内存自动选模型（8 GB 到 96 GB+ 分档）
- 提供语音、浏览器、手机等可选 add-on，各为独立仓库

## 适用场景

- Claude Code 用量限额触顶后无缝切到本地模型继续编码
- 无 API key 的离线本地编码环境
- 多设备会话管理与浏览器/语音扩展场景

## 场景标签

`编码 Agent` `推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L46: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L53:  01. What I built. The glue that makes local models usable inside Claude Code
> L61: - 🔋 **`bin/keepgoing`** + `bin/keepgoing.py`: finds your last Claude Code conversation in this folder and resumes i

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 25 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 3361 --> 3571
    line [3382, 3388, 3389, 3394, 3398, 3401, 3402, 3378, 3486, 3491, 3494, 3499, 3501, 3510, 3514, 3520, 3522, 3524, 3525, 3528, 3531, 3536, 3539, 3541, 3554]
```

2026-10-27 3,382 → 2026-11-29 3,554（+172）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `8266ec76c277` · [字段定义](../../DATASET.md)*
