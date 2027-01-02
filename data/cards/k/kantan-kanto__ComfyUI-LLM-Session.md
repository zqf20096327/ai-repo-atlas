# kantan-kanto/ComfyUI-LLM-Session

⭐ 44 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/kantan-kanto/ComfyUI-LLM-Session) · 个人维护 · 中文 README

**在 ComfyUI 内运行本地 GGUF 模型的会话节点集**

一组 ComfyUI 自定义节点，通过 llama-cpp-python 在 ComfyUI 工作流内部运行 GGUF 模型，不依赖 Ollama 等外部运行时。提供保留会话历史的聊天节点、模型间对话节点（Dialogue Cycle）和手动卸载 VRAM 的输出节点；支持图像分析（mmproj 自动检测）与 Gemma 4 的音频输入，会话可跨执行持久化恢复。通过 git clone 安装到 custom_nodes，Vision 支持依赖特定 llama-cpp-python 构建，部分多模态模型在 PyPI 版本上不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话持久化：历史与状态按 session ID 保存，可跨执行恢复
- 模型间对话节点：不同模型/角色可互相评析、修订回答
- 图像与音频输入（AUDIO 仅限 Gemma 4），mmproj 自动检测
- Standard/Simple 双节点变体，Simple 版支持 JSON 配置高级参数

## 适用场景

- 在 ComfyUI 工作流中直接调用本地 GGUF 模型生成文本
- 用两个模型互相对话来测试提示词与角色设置是否有效
- 长会话场景下保存并恢复对话历史与缓存

## 场景标签

`工作流自动化` `聊天机器人` `多模态` · 领域:效率与自动化

## 证据(README 行号)

> L7: A local LLM execution environment that runs GGUF models via llama.cpp entirely inside **ComfyUI**, without external 
> L35: - **ComfyUI-native nodes**: chat and model-to-model dialogue run inside ComfyUI
> L48: ### LLM Session Chat

## 星数曲线

```mermaid
xychart-beta
    title "kantan-kanto/ComfyUI-LLM-Session 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 38 --> 45
    line [39, 40, 44, 44]
```

2026-12-21 39 → 2027-01-02 44（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `ef136fc98e76` · [字段定义](../../DATASET.md)*
