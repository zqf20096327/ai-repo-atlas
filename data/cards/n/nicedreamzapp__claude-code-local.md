# nicedreamzapp/claude-code-local

⭐ 3,624 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**让 Claude Code 在用量耗尽后切换到本地模型继续工作**

一个 Python 代理服务器（proxy/server.py），以 Anthropic Messages API 格式直接响应 Claude Code，用 Apple MLX（Mac）或 llama.cpp（Linux/Windows）在本地运行开源模型，无需 API key。附带的 keepgoing 命令在 Claude 用量达到上限后于同一终端恢复上一次对话到本地或免费云模型；setup 按机器内存自动选模型，并提供 Doctor 诊断脚本、桌面启动器与语音/浏览器/手机等附加组件。依赖已安装的 Claude Code。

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

- 代理服务器直接说 Anthropic API 格式，无需中间转换层
- keep going：同一会话从 Claude 恢复到本地或免费云模型
- 按 Mac 内存自动选择模型档位（8GB 到 96GB+）
- 支持流式输出、工具调用 JSON 修复与 prompt 缓存复用

## 适用场景

- Claude Code 5 小时/每周用量达到上限后继续编码
- 在离线或隐私要求环境下运行 Claude Code 工作流
- 在 8-16GB 小内存 Mac 上运行本地编码助手

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L44: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L51:  01. What I built. The glue that makes local models usable inside Claude Code
> L148: - 🍎 A Mac with **Apple Silicon** (M1 or newer). On Linux or Windows, see below

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 24 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 3354 --> 3648
    line [3378, 3486, 3491, 3494, 3499, 3501, 3510, 3514, 3520, 3522, 3524, 3525, 3528, 3531, 3536, 3539, 3541, 3554, 3561, 3566, 3570, 3578, 3605, 3624]
```

2026-11-06 3,378 → 2026-12-06 3,624（+246）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `5ec12526cf87` · [字段定义](../../DATASET.md)*
