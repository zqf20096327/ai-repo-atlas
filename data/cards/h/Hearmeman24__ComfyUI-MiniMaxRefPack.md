# Hearmeman24/ComfyUI-MiniMaxRefPack

⭐ 47 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Hearmeman24/ComfyUI-MiniMaxRefPack) · [官网](https://hearmemanai.com/runpod-templates/minimax-h3/) · 个人维护

**为 ComfyUI 的 MiniMax H3 参考图生视频管理素材并自动写提示词**

一个 ComfyUI 自定义节点包，包含 Reference Manager 与 Image References Manager 两个节点：通过节点内 UI 上传图片、视频、音频参考，输出固定数量的接口一次性接入 MiniMax H3 参考生视频/图像编辑节点，并保存可跨安装迁移的 JSON 配置。提示词生成提供三种路径：OpenRouter 托管多模态模型、本机任意 OpenAI 兼容服务器（带本地端口自动扫描）、或直接透传用户文本。目标用户是使用 ComfyUI 搭建 MiniMax H3 工作流的创作者；依赖已安装的 ComfyUI 与相应模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 节点内上传参考素材，20 个输出一次接线，替换素材无需改图结构
- 三种提示词来源：openrouter / 本地 OpenAI 兼容服务器 / 文本直通
- Local LLM 按钮扫描本机常用端口并自动填入 URL 与模型 id（仅回环）
- 配置导出/导入 JSON，并区分视频与图像两类节点配置

## 适用场景

- 在 ComfyUI 里用参考图/视频/音频做 MiniMax H3 生视频
- 不想手动写六段式提示词，让多模态模型代写
- 在多个 ComfyUI 安装或 Runpod 实例间迁移工作流配置
- 本机跑 Ollama/LM Studio 等本地模型生成提示词，素材不出机器

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: One node that manages every reference for **MiniMax H3 Reference to Video**, writes the prompt for you, and saves th
> L13: - **Auto prompting.** A multimodal model looks at your references, reads your direction text, and writes a full Min

## 星数曲线

```mermaid
xychart-beta
    title "Hearmeman24/ComfyUI-MiniMaxRefPack 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-20"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-12-18 47 → 2026-12-20 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `4cac58654788` · [字段定义](../../DATASET.md)*
