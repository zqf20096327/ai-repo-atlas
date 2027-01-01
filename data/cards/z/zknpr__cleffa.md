# zknpr/cleffa

⭐ 10 · Python · MIT · 推送 2026-10-17 · [GitHub](https://github.com/zknpr/cleffa) · [官网](cleffa.zknpr.xyz) · 个人维护

**Apple Silicon 上的 C+Metal 本地引擎：本地运行 Cloudflare Clef 系列模型**

用 C11 与 Metal 4 张量算子实现 Clef 27B、Clef-Flash 9B 与 Clef-Omni 30B-A3B 的本地推理，输入一段 SystemOne 请求即在一次 prefill 中输出带类型与概率的结构化决策，支持图像、视频与（Omni 的）音频。权重为 BF16 GGUF，由脚本从 Hugging Face 固定版本下载、哈希校验并逐张量比对转换。内置 HTTP 服务器支持微批处理与前缀/模板缓存，文档给出与托管 API 及 FP32 参考的一致性与延迟数据。仅在 M5 Max 128GB/macOS 27 上验证，需 Xcode 命令行工具编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C11+Metal 4 实现，BF16 权重不做量化，单次 prefill 输出类型化决策
- download_models.sh 固定版本下载并用清单哈希与逐张量比对校验 GGUF
- HTTP 服务器支持微批处理、保活 GPU 与可选精确前缀/模板缓存
- 本地 FP32/FP64 参考语料作为内核改动的一致性门禁

## 适用场景

- 在 Apple Silicon 上离线运行 Clef 系列模型做图像/视频/音频决策判断
- 通过 /v1/systemone 接口为应用提供本地结构化判定服务
- 复现或验证模型精度与延迟数据

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A small C + Metal engine for Cloudflare/clef (27B),
> L8: It returns typed decisions (the Jev/SystemOne request and response format) from one prefill pass,
> L44: ./clef -m gguf/clef-flash.gguf requests.jsonl      # one SystemOne request per line

## 星数曲线

```mermaid
xychart-beta
    title "zknpr/cleffa 星数(近 7 点)"
    x-axis ["2026-10-19", "2026-10-22", "2026-10-31", "2026-11-06", "2026-11-08", "2026-12-30", "2027-01-01"]
    y-axis "stars" 4 --> 11
    line [5, 6, 7, 6, 7, 10, 10]
```

2026-10-19 5 → 2027-01-01 10（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6a7d15fb5c42` · [字段定义](../../DATASET.md)*
