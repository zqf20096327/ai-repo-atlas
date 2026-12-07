# skydiscover-ai/jitengine

⭐ 46 · Python · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/skydiscover-ai/jitengine) · [官网](https://jitengine.ai) · 组织维护

**为 Apple silicon Mac 定制的本地 LLM 推理服务引擎合集**

针对特定模型（Qwen3.6-35B-A3B、Qwen3.8-Flash-Next、Flint、Qwen3-1.7B）与 Apple silicon 硬件动态构建的 LLM serving 引擎集合，通过 install.sh 一行命令安装对应芯片与内存的预构建版本，在 8080 端口提供 OpenAI 与 Anthropic 兼容 API，并可一键启动 Claude Code、Codex、OpenCode、Pi 等编码代理指向本地模型。构建流程由编码代理自动编辑、测试并做基准对比，保留通过全部检查的版本。引擎按 Mac 芯片与内存分两种构建，含 SSD 专家流式读取与内存预算自适应机制。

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

- 按 Mac 芯片与内存选择预构建引擎，install.sh 一行安装
- 同时提供 OpenAI 与 Anthropic 兼容 API（含工具调用）
- jitengine claude/codex/opencode/pi 一键在本地模型上启动编码代理
- 内存不足时自动调整预算并从 SSD 读取专家权重

## 适用场景

- 在 Apple silicon Mac 上本地部署 Qwen3.6 或 Flash-Next 并对外提供 API
- 把 Claude Code/Codex 等编码代理接到本地模型上运行
- 在 24-48 GB 内存的 Mac 上运行 MoE 大模型推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: JITEngine is a collection of LLM serving engines that SkyDiscover builds on the
> L30: The engine serves the OpenAI and Anthropic APIs:
> L84: Each command starts the engine if it is not running, then the agent on the local model for that session only; nothi

## 星数曲线

```mermaid
xychart-beta
    title "skydiscover-ai/jitengine 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-26", "2026-12-02", "2026-12-07"]
    y-axis "stars" 38 --> 47
    line [39, 41, 42, 44, 45, 46, 46]
```

2026-11-08 39 → 2026-12-07 46（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `7cc2c546ac62` · [字段定义](../../DATASET.md)*
