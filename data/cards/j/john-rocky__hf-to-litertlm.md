# john-rocky/hf-to-litertlm

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/john-rocky/hf-to-litertlm) · [官网](https://john-rocky.github.io/) · 个人维护

**把 Hugging Face 开源 LLM/VLM 转成端侧 LiteRT-LM 文件的转换器**

一个自定义转换工具：读取 Hugging Face 上的开放权重模型，生成可在 Google LiteRT-LM 运行时（Android/iOS/macOS/Windows/Linux）加载的 .litertlm 文件，支持 float32、动态 int8、blockwise int4 等量化配方与 GPU composite 输出。覆盖 Qwen、LFM、granite、Falcon-H1 等架构的 finetune，自动合并 LoRA/PEFT，拒绝 gated、remote-code 和预量化仓库；内置 8 题 QA 门控、lock 文件字节级复验（verify_lock.py），并维护 123 个已发布转换的手机/Mac 实测速度表。可用 uvx 从 PyPI 直接调用，混合架构需 clone 源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 123 个已发布转换，附带手机/Mac 实测 decode 速度表
- 自动合并 LoRA/PEFT，拒绝 gated/remote-code/预量化仓库并说明原因
- 8 题聊天门控与 verify_lock.py 字节级复验保证转换结果
- 支持文字、OCR、说话人分离、Kokoro 语音合成、转写翻译等多任务转换

## 适用场景

- 把开源模型转成 .litertlm 嵌入 Android/iOS 应用
- 查找某模型是否已有现成端侧转换版本及实测速度
- 验证自己 finetune 的模型在端侧运行时输出与原模型一致

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: # hf-to-litertlm
> L3: Convert open-weight Hugging Face LLMs and VLMs into `.litertlm` files for Google's LiteRT-LM runtime (Android, iOS, 
> L71: `convert.py` handles finetunes of Qwen3.5, LFM2.5, MiniCPM5, granite-4.0-h, Falcon-H1 and Nemotron-H, and every den

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/hf-to-litertlm 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-21 32 → 2026-12-20 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `612475c8d632` · [字段定义](../../DATASET.md)*
