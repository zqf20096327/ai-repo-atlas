# john-rocky/hf-to-litertlm

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/john-rocky/hf-to-litertlm) · [官网](https://john-rocky.github.io/) · 个人维护

**把 Hugging Face 开源 LLM/VLM 转换为端侧 LiteRT-LM 文件的转换器**

将开放权重的 Hugging Face 大模型与视觉语言模型转换为可在 Android/iOS/macOS/Windows/Linux 上由 LiteRT-LM 运行时加载的 .litertlm 文件。除通用转换路径外，还覆盖说话人分离、语音合成（Kokoro）、OCR 检测识别等模型的路由；支持 LoRA/PEFT 微调自动合并、int8/int4 量化、GPU retrofit 复合包，并对每个转换执行八题问答或文本续写校验，输出 lock 文件可复现校验。已发布 123 个转换，附手机与 Mac 上的实测解码速度表。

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

- 一条命令完成 HF 模型到 .litertlm 的转换（uvx hf-to-litertlm）
- 支持 LoRA/PEFT 自动合并与 float32/int8/int4 量化配方
- 内置质量门：8 题问答校验、lock 文件字节级复现校验
- 已发布 123 个转换，附手机/Mac 各后端的解码速度实测表

## 适用场景

- 把开源模型部署到 Android 或 iOS 应用中做端侧推理
- 将微调后的 LoRA 权重转成可在手机上运行的包
- 为端侧选型查询各模型在手机 GPU/NPU 上的实测速度

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Convert open-weight Hugging Face LLMs and VLMs into `.litertlm` files for Google's LiteRT-LM runtime (Android, iOS, 
> L51: uvx hf-to-litertlm <org>/<model>
> L71: `convert.py` handles finetunes of Qwen3.5, LFM2.5, MiniCPM5, granite-4.0-h, Falcon-H1 and Nemotron-H, and every den

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/hf-to-litertlm 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-23 32 → 2026-12-22 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `860beb572e2c` · [字段定义](../../DATASET.md)*
