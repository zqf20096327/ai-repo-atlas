# john-rocky/hf-to-litertlm

⭐ 33 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/john-rocky/hf-to-litertlm) · [官网](https://john-rocky.github.io/) · 个人维护

**把开源 Hugging Face 大模型转换成端侧 LiteRT-LM 文件的转换器**

一个转换工具链：读取 Hugging Face 上的开放权重 LLM/VLM/语音/OCR 模型，生成可在 Google LiteRT-LM 运行时（Android/iOS/macOS/Windows/Linux）加载的 .litertlm 文件。附带 GPU 图重写工具（fast.py、decode_form.py）、tflite 优化工具、锁文件校验（verify_lock.py）与质量检查（聊天模板答 8 题、与原模型对照续写）。已发布 129 个转换及手机/Mac 实测速度表；拒绝 gated、remote-code、预量化仓库。通过 PyPI 包或克隆仓库使用，需 uv。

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

- 一条命令将 HF 开源权重转换为 .litertlm 并输出实测速度
- 转换后自动校验：与原模型对照答案/续写，锁文件逐字节复建验证
- GPU 图重写与 draft model 嵌入工具，可就地修改文件
- 支持 LoRA/PEFT 微调合并与混合架构（granite-4.0-h、Falcon-H1、Zamba2、Nemotron-H）

## 适用场景

- 把自己微调的开源模型部署到 Android/iOS 应用端侧运行
- 为已有模型生成 GPU 优化版本并在手机/Mac 上测速
- 查找已转换好的端侧模型并按 repo 名直接加载

## 场景标签

`微调` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Convert open-weight Hugging Face LLMs and VLMs into `.litertlm` files for Google's LiteRT-LM runtime (Android, iOS, 
> L78: uvx hf-to-litertlm <org>/<model>
> L98: `convert.py` handles finetunes of Qwen3.5, LFM2.5, MiniCPM5, granite-4.0-h, Falcon-H1 and Nemotron-H, and every den

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/hf-to-litertlm 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-24", "2027-01-02"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-12-04 32 → 2027-01-02 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b710bfa6644f` · [字段定义](../../DATASET.md)*
