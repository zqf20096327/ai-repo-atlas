# loopai-hq/pulsar

⭐ 22 · C++ · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/loopai-hq/pulsar) · 组织维护

**Mac 上本地运行 Qwen 与 Muse Glimmer 的推理服务器**

面向 Apple Silicon 的本地 LLM 推理引擎，以 macOS arm64 压缩包发布，解压后通过 `pulsar serve` 启动模型并开放本地 HTTP 端点（OpenAI 与 Anthropic 格式）。内置 speculative decoding 机制（小模型猜、大模型验证），GPU 代码针对 Apple 芯片编写。支持 5 个模型的启动命令，新引擎仅用于 M5，M3/M4/M6 运行旧引擎。基于 Splash（Apache 2.0），需 Python 3.12–3.14。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI (/v1) 与 Anthropic 两种 API 端点格式
- speculative decoding：小模型草拟、大模型逐步验证
- 5 个模型的启动命令表，含下载体积与适用场景列
- 附 docs/BENCHMARKS.md 提供完整测试与设置

## 适用场景

- 在 MacBook 上离线运行 Qwen 或 Muse Glimmer 聊天
- 为 OpenCode/Claude Code/Codex 提供本地模型后端
- 给任意应用提供本地 OpenAI 兼容接口

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Run Qwen and Muse Glimmer on your Mac, fast.
> L43: Any other app: use `http://127.0.0.1:8000/v1` (OpenAI) or `http://127.0.0.1:8000` (Anthropic).

## 星数曲线

```mermaid
xychart-beta
    title "loopai-hq/pulsar 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-10", "2026-12-14", "2026-12-28"]
    y-axis "stars" 14 --> 23
    line [15, 16, 21, 22, 22]
```

2026-11-29 15 → 2026-12-28 22（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ea034e41bb02` · [字段定义](../../DATASET.md)*
