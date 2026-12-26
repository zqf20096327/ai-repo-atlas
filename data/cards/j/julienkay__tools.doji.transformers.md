# julienkay/tools.doji.transformers

⭐ 24 · C# · MIT · 推送 2026-12-20 · [GitHub](https://github.com/julienkay/tools.doji.transformers) · 组织维护

**供 Unity 开发者在端上运行预训练 Transformer 模型的包**

将 Hugging Face Transformers 移植到 Unity 的软件包，基于 Unity Inference Engine（Sentis）实现端上文本生成：加载预训练模型后按聊天模板格式化消息，并将回复流式输出到 Unity 应用。支持 SmolLM2、Llama、Phi-3、Qwen 系列模型与 Sentis、ONNX、GGUF 文件格式，提供文本生成与视觉语言两个示例场景，生成默认使用 GPU 计算。要求 Unity 6.3 及以上版本，通过 OpenUPM 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 SmolLM2、Llama、Phi-3、Qwen2/Qwen3 等模型及 Sentis/ONNX/GGUF 三种文件格式
- 按模型聊天模板格式化消息，回复流式输出到 Unity 应用
- 提供 C# 脚本 API、文本生成与视觉语言示例场景
- 提供 RTX 3060 上多款模型 GGUF 量化的 tokens/s 与显存占用实测数据

## 适用场景

- 在 Unity 应用中集成端上聊天文本生成
- 加载本地或 Hugging Face 上的模型文件做推理实验
- 在 Unity 场景中实现图片输入的视觉语言对话示例

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L3: A Unity port of Hugging Face Transformers for on-device text generation. Load a pretrained language model, format me
> L9: Run SmolLM2, Llama, Phi-3, Qwen2, Qwen3, and Qwen3.5 with support for Sentis, ONNX, and GGUF model files. See Loadin

## 星数曲线

```mermaid
xychart-beta
    title "julienkay/tools.doji.transformers 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-22", "2026-12-26"]
    y-axis "stars" 23 --> 26
    line [25, 24, 24]
```

2026-11-27 25 → 2026-12-26 24（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `360675139988` · [字段定义](../../DATASET.md)*
