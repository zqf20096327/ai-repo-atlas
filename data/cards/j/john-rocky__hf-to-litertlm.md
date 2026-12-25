# john-rocky/hf-to-litertlm

⭐ 33 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/john-rocky/hf-to-litertlm) · [官网](https://john-rocky.github.io/) · 个人维护

**把 Hugging Face 开源模型转换为 LiteRT-LM 端侧格式**

一个开源权重转换工具：将 Hugging Face 上的 LLM/VLM checkpoint 转为可在 Google LiteRT-LM 运行时上加载的 .litertlm 文件，目标平台覆盖 Android、iOS、macOS、Windows、Linux。README 发布了 124 个已完成的转换及实测速度数据，支持聊天、推理、视觉、OCR、语音转写与翻译等任务的模型。转换后自动做质量校验（对比生成结果）、提供 lock 文件字节级复核，并可通过 PyPI 的 uvx 命令一行完成转换；gated、remote-code 和预量化仓库会被拒绝并说明原因。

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

- uvx hf-to-litertlm <org>/<model> 一行命令从 PyPI 运行转换
- 已发布 124 个转换，附手机与 Mac 上的 decode 速度实测数据
- 转换后自动对比 8 个测试问题/续写结果做质量校验，lock 文件可字节级复核
- 支持 int8/int4 量化及 GPU composite bundle 输出

## 适用场景

- 为 Android/iOS 应用寻找或请求已转换的端侧模型文件
- 把自己微调的模型转成手机可运行的 .litertlm 格式
- 查看各开源模型在手机 CPU/GPU/NPU 上的实测推理速度

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Convert open-weight Hugging Face LLMs and VLMs into `.litertlm` files for Google's LiteRT-LM runtime (Android, iOS, 
> L51: uvx hf-to-litertlm <org>/<model>
> L79: ## Converted models

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/hf-to-litertlm 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-24", "2026-12-25"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-26 32 → 2026-12-25 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2157b8016d5d` · [字段定义](../../DATASET.md)*
