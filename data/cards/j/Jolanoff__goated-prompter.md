# Jolanoff/goated-prompter

⭐ 13 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/Jolanoff/goated-prompter) · 个人维护

**本地图像/视频模型提示词生成工作室**

React + Tailwind 前端配合 Python 后端与语言/视觉模型的本地提示词工具：应用本身只写提示词，不生成图像或视频。支持从文本与最多四张参考图构建面向目标模型的提示词、变体批量生成、MiniMax H3 视频提示词（4–15 秒片段、符号引用、输出校验）与保存的提示词库。推理引擎为本地 llama.cpp 的 llama-server 或 OpenAI 兼容端点，模型权重需另行下载，示例模型文件约 6.6 GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 面向多个图像/视频目标模型的目标适配器（格式、语法、密度包络）
- Prompt Builder 支持最多四张参考图，可混合不同图像的脸、姿态与光照
- MiniMax H3 工作流含符号引用 token、引用角色分析与输出校验修复
- 支持本地 llama.cpp（llama-server）或 OpenAI 兼容端点，任务可取消

## 适用场景

- 为 FLUX、Qwen Image 等图像模型生成格式匹配的提示词
- 从参考图组合人脸、姿态与光照构建新图像提示词
- 为 MiniMax H3 编写带图像/视频/音频引用的视频提示词
- 将一条参考提示词批量扩展为多个变体并逐行导出

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L15: Goated Prompter pairs a **React + Tailwind interface** with a **Python backend** and a language/vision model. Contr
> L18: > **This app writes prompts, not images or videos.** Copy the output into your preferred generation tool. Model wei
> L32: - **Your inference setup:** managed local **llama.cpp** or an **OpenAI-compatible endpoint**, with shared generatio

## 星数曲线

```mermaid
xychart-beta
    title "Jolanoff/goated-prompter 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `af25d7713b35` · [字段定义](../../DATASET.md)*
