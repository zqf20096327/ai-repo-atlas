# espnet/espnet

⭐ 10,032 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/espnet/espnet) · [官网](https://espnet.github.io/espnet/) · 组织维护

**面向研究者的端到端语音处理工具包：识别/合成/翻译等**

基于 PyTorch 的端到端语音处理工具包，覆盖语音识别、文本转语音、语音翻译、语音增强、说话人日志、歌唱合成、语音语言模型等任务。提供 Kaldi 风格的可复现 recipe（从数据准备到评分）、200+ 语料模板与数百个 Hugging Face 预训练模型。提供 CLI、Python API、MCP server 与 Docker 镜像四种调用方式；ESPnet1 已不再支持，需使用 ESPnet2 或 ESPnet3。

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

- CLI/Python/MCP/Docker 四种方式调用同一批模型
- Kaldi 风格 recipe：每个语料一个 run.sh，从下载到评分
- 支持 ASR/TTS/SVS/SE/SS/ST/SLU/SPK/LID/SSL/SpeechLM/Codec 等任务模板
- 训练可扩展：DDP、多节点、Slurm/MPI、DeepSpeed

## 适用场景

- 对音频做转写、翻译或合成语音
- 在公开语料上复现或训练语音模型
- 让 Claude/Cursor 等 agent 通过 MCP 调用语音任务
- 本地运行语音对话系统（sds1 recipe）

## 场景标签

`语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L20: ESPnet is an end-to-end speech processing toolkit built on PyTorch. It covers speech recognition, text-to-speech, s
> L28: pip install espnet              # run pretrained models
> L101: An MCP server offering the same six tasks as tools, so Claude, Cursor or another agent calls them itself.

## 星数曲线

```mermaid
xychart-beta
    title "espnet/espnet 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 10008 --> 10035
    line [10010, 10011, 10013, 10016, 10017, 10019, 10020, 10022, 10020, 10022, 10023, 10024, 10026, 10027, 10030, 10031, 10029, 10031, 10033, 10032, 10032]
```

2026-11-08 10,010 → 2026-12-08 10,032（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b32531b40b49` · [字段定义](../../DATASET.md)*
