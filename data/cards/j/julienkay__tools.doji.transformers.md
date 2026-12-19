# julienkay/tools.doji.transformers

⭐ 25 · C# · MIT · 推送 2026-12-02 · [GitHub](https://github.com/julienkay/tools.doji.transformers) · 组织维护

**在 Unity 中用 Sentis 运行预训练 transformer 语言模型的包**

Unity 版的 Hugging Face transformers 移植：通过 Unity Inference Engine（Sentis）在设备端运行语言模型，支持从 ONNX 导出或 llama.cpp 的 GGUF 文件加载，提供 C# API（AutoModelForCausalLM/AutoTokenizer）与文本生成示例。模型首次使用时从 Hugging Face Hub 下载；GGUF 的量化权重在 GPU 上保持量化状态，分词器与聊天模板从同一文件读取。面向 Unity 开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 ONNX 导出与 llama.cpp GGUF 文件两种加载来源
- GGUF 量化权重在 GPU 上保持量化，含 Llama/Qwen2/Qwen3/Qwen3.5/Phi-3
- API 与模型跟随 Hugging Face transformers，聊天模板基于 Jinja
- README 提供 RTX 3060 上 Qwen3 8B/14B/32B 的 tokens/s 与显存测量

## 适用场景

- 在 Unity 应用或游戏中离线运行本地语言模型生成文本
- 在设备端加载 GGUF 量化模型做推理
- 为 Diffusers 类图像生成流程提供文本编码器与分词器

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A Unity port of Hugging Face transformers. Run language models on-device with Unity Inference Engine, from ONNX expo
> L22: using Doji.AI.Transformers;
> L34: var model = await AutoModelForCausalLM.FromPretrainedAsync(repo, ggufFile: file);

## 星数曲线

```mermaid
xychart-beta
    title "julienkay/tools.doji.transformers 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-19"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-26 25 → 2026-12-19 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d0dd455983b0` · [字段定义](../../DATASET.md)*
