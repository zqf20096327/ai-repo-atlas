# sanyam47/unleash-agent

⭐ 33 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/sanyam47/unleash-agent) · 个人维护

**本地优先的自主编码 Agent，让 1.5B–14B 本地模型执行 OS 任务**

本地优先的自主 AI 编码/OS 控制平台：按模型参数规模自适应切换上下文预算与提示策略，包含 AST 语法门、Docker 隔离测试、密钥泄漏扫描等 6 层完成度校验，3-pass 精准 diff 修改文件并提供 Git 快照回滚。语音链路使用离线 Silero VAD + faster-whisper 与 Piper ONNX TTS。通过 Ollama 运行本地模型，可桥接 Kaggle 免费 GPU 做 QLoRA 微调并烧录 GGUF 回本地。针对 6GB VRAM 消费级 GPU 做顺序中继以避免 OOM。需要 Python 3.10+ 与 Ollama，Docker 可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 参数自适应架构：按 1.5B/8B/14B/云端自动切换策略
- 6 层 DoD 校验：AST、语义、DOM、反占位符、Docker/浏览器门、安全扫描
- 3-pass 精准 diff 与 Git 影子检查点回滚
- Kaggle Dual T4 云端 QLoRA 微调桥接，产出 GGUF 烧入 Ollama

## 适用场景

- 在离线/低配笔记本上运行自主编码 Agent
- 让本地小模型执行带自动化校验的代码修改任务
- 免费云端 GPU 微调个性化本地模型并一键导入 Ollama

## 场景标签

`编码 Agent` `微调` `语音合成` `语音识别` · 领域:编码与开发

## 证据(README 行号)

> L22: **Unleash-Agent Studio** is a **local-first Autonomous AI Operating System and Training Platform**. It gives lightw
> L34: * **Parameter-Adaptive Architecture (`adaptive_tier.py`):** Automatically detects the active model size (`COMPACT ≤

## 星数曲线

```mermaid
xychart-beta
    title "sanyam47/unleash-agent 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-07"]
    y-axis "stars" 28 --> 34
    line [29, 31, 32, 33, 33]
```

2026-11-29 29 → 2026-12-07 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `0bb3fa7f2369` · [字段定义](../../DATASET.md)*
