# espnet/espnet

⭐ 10,027 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/espnet/espnet) · [官网](https://espnet.github.io/espnet/) · 组织维护

**端到端语音处理工具包：识别/合成/翻译等任务一站式**

基于 PyTorch 的端到端语音处理工具包，覆盖语音识别、TTS、语音翻译、语音增强、说话人分离、歌声合成、语音语言模型等任务。每个语料库提供 Kaldi 风格的可复现 run.sh 配方，从数据准备到评分统一流程；在 Hugging Face 上发布数百个预训练模型。可通过 pip 安装后用 CLI、Python API、MCP server 或 Docker 镜像调用推理，ESPnet3 配方可将训练模型打包为 Gradio 应用发布。ESPnet1 不再支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 ASR/TTS/ST/SE/SS/SVS/SLU/SPK/DIAR 等十余类语音任务
- CLI、Python、MCP server、Docker 四种调用方式，同一批模型
- Kaldi 风格 run.sh 配方覆盖 200+ 语料库，含训练与评分
- 数百个预训练模型发布于 Hugging Face，含 OWSM 系列

## 适用场景

- 训练或微调语音识别、语音合成模型
- 直接调用预训练模型做转录、翻译、增强、对齐
- 通过 MCP 让 agent 调用语音任务工具
- 按配方复现论文级基线并发布自己的模型 demo

## 场景标签

`语音识别` `语音合成` `微调` `模型训练` · 领域:内容生成

## 证据(README 行号)

> L20: ESPnet is an end-to-end speech processing toolkit built on PyTorch. It covers speech recognition, text-to-speech, s
> L97: pip install "espnet[mcp]"
> L101: An MCP server offering the same six tasks as tools, so Claude, Cursor or another agent calls them itself.

## 星数曲线

```mermaid
xychart-beta
    title "espnet/espnet 星数(近 20 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 9990 --> 10030
    line [9998, 9997, 9999, 10001, 9993, 10010, 10011, 10013, 10016, 10017, 10019, 10020, 10022, 10020, 10022, 10023, 10024, 10026, 10027, 10027]
```

2026-10-29 9,998 → 2026-12-01 10,027（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `18a1863218eb` · [字段定义](../../DATASET.md)*
