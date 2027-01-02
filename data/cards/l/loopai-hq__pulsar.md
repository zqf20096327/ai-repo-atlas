# loopai-hq/pulsar

⭐ 23 · C++ · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/loopai-hq/pulsar) · 组织维护

**在 Mac 上本地运行 Qwen 等 LLM 的推理引擎，供编码 agent 调用**

面向 Apple silicon 的本地 LLM 推理引擎：通过 serve 命令启动 Qwen4-35B-A3B、Muse Glimmer 1.5、Inkling 2 Mini 等模型，同时处理多个并发请求（可配置 --max-concurrent-requests）。采用推测解码机制——小模型猜词、大模型一步验证，GPU 代码针对 Apple silicon 编写。内置 Python，以 tar.gz 压缩包分发，无需编译；启动后暴露 OpenAI 与 Anthropic 兼容端点，Web 界面在 127.0.0.1:8000。README 声明基于 Splash 构建，Apache 2.0 许可。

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

- 推测解码：小模型猜词、大模型验证，输出大模型结果
- 暴露 OpenAI(/v1) 与 Anthropic 兼容端点，可接入 OpenCode/Claude Code/Codex 等编码 agent
- 支持并发多请求并给出吞吐基准数据（M5 Max, 128 GB）
- 支持 M3–M6 全系 Apple silicon Mac

## 适用场景

- 在 Mac 上本地运行模型给编码 agent 使用
- 为本地开发环境提供 OpenAI 兼容 API
- 同时运行多个编码任务并统计总吞吐

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17:    ./pulsar serve --model mlx-community/Qwen4-35B-A3B-4bit-text --language-only
> L44: Any other app: use `http://127.0.0.1:8000/v1` (OpenAI) or `http://127.0.0.1:8000` (Anthropic).

## 星数曲线

```mermaid
xychart-beta
    title "loopai-hq/pulsar 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-14", "2027-01-01", "2027-01-02"]
    y-axis "stars" 15 --> 24
    line [16, 21, 22, 23, 23]
```

2026-12-04 16 → 2027-01-02 23（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `83900e083d4a` · [字段定义](../../DATASET.md)*
