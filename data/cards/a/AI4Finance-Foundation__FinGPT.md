# AI4Finance-Foundation/FinGPT

⭐ 21,775 · Jupyter Notebook · MIT · 推送 2026-12-07 · [GitHub](https://github.com/AI4Finance-Foundation/FinGPT) · [官网](https://fingpt.io) · 组织维护

**面向金融场景的开源金融大语言模型项目**

由 AI4Finance Foundation 维护的开源金融大语言模型项目，提供基于 Llama2、ChatGLM2、Falcon、Bloom 等基座模型经 LoRA 微调的金融模型，覆盖金融情感分析、关系抽取、命名实体识别、金融问答与股价走势预测（FinGPT-Forecaster）等任务；配套发布指令微调数据集与 Benchmark。模型托管在 HuggingFace，支持在单张 RTX 3090 上以 8bit/QLoRA 微调，也提供云端 API 推理路径与 Replit 运行指引。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 25.3 天,年发版 1,35 位贡献者
- 涨星:近 1 天 **+5**(自 20261016 起算)
- 安装:github 包 `release-assets` 月下载无数据
- 平台:— · 协议:OPENAI-API

## 能力要点

- 提供多任务金融 LLM（llama2/falcon/bloom/mpt/chatglm2/qwen 基座 LoRA 微调）
- 发布金融指令微调数据集（情感分析、关系抽取、NER、QA 等 6 类）
- FinGPT-Forecaster 提供股票走势预测的 HuggingFace Space 演示
- 支持 LoRA/8bit/QLoRA 在单张 RTX 3090 上微调

## 适用场景

- 对金融新闻和推文做情感分析
- 预测个股未来一周的价格走势
- 训练自己的金融领域微调模型
- 复现金融 LLM 基准测试结果

## 场景标签

`金融量化` `微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L22: FinGPT is an open-source financial large language model project developed and maintained by the AI4Finance Foundati
> L111:  * FinGPT v3 series are LLMs finetuned with the LoRA method on the News and Tweets sentiment analysis dataset whic

## 星数曲线

```mermaid
xychart-beta
    title "AI4Finance-Foundation/FinGPT 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 21517 --> 21796
    line [21540, 21548, 21555, 21557, 21564, 21568, 21577, 21581, 21586, 21592, 21594, 21595, 21649, 21681, 21695, 21713, 21724, 21730, 21732, 21741, 21747, 21752, 21757, 21761, 21767, 21773, 21773]
```

2026-11-08 21,540 → 2026-12-08 21,773（+233）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `0d089fcb3cb0` · [字段定义](../../DATASET.md)*
