# john-rocky/hf-to-litertlm

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/john-rocky/hf-to-litertlm) · [官网](https://john-rocky.github.io/) · 个人维护

**把 Hugging Face 开源 LLM/VLM 转换为端侧 LiteRT-LM 文件的转换器**

一个模型格式转换工具：将 Hugging Face 上的开放权重模型转换为 Google LiteRT-LM 运行时使用的 .litertlm 文件，覆盖 Android/iOS/macOS/Windows/Linux 端侧运行场景。支持 Qwen3.5、LFM2.5、Falcon-H1、granite-4.0-h 等混合架构的 finetune，自动合并 LoRA/PEFT，拒绝 gated、remote-code 与预量化仓库并说明原因；转换后通过 8 个测试问题或文本续写对比做质量门控，verify_lock.py 可按 lock 文件逐字节复验。已发布 123 个转换，附手机与 Mac 上的实测速度。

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

- 一条命令转换：uvx hf-to-litertlm <org>/<model>，输出 .litertlm 与 lock 文件
- 支持 float32 / 动态 int8 / 分块 int4 量化配方及 GPU composite 形式
- 自动合并 LoRA 与 PEFT finetune，转换后做 8 题质量门控与逐字节复验
- 已收录 123 个转换，含手机/Mac 的 CPU、GPU、NPU 实测解码速度

## 适用场景

- 把开源模型带进 Android/iOS 应用前先转成端侧可运行格式
- 查找某模型是否已有转换版本并查看真机速度数据
- 转换自己的 finetune（含 LoRA）用于端侧部署

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Convert open-weight Hugging Face LLMs and VLMs into `.litertlm` files for Google's LiteRT-LM runtime (Android, iOS, 
> L42: uvx hf-to-litertlm <org>/<model>

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/hf-to-litertlm 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-20 32 → 2026-12-19 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `578818580f07` · [字段定义](../../DATASET.md)*
