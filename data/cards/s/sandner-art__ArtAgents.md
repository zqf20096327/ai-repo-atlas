# sandner-art/ArtAgents

⭐ 18 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/sandner-art/ArtAgents) · 个人维护

**给艺术家/设计师用本地 LLM 代理做提示词工程与图像打标的工具包**

原型级框架，通过预设或自定义的专门化 AI 代理（Designer、Photographer、Styler 等）与多代理 Team 工作流生成提示词、描述、图像字幕等文本输出。以 Ollama 作为本地模型服务后端，也支持 OpenAI 兼容视觉后端；提供聊天界面、多模态输入、Sweep 系统实验、数据集字幕工具与 LoRA 测试循环，配置经由外部 JSON 文件。界面基于 Gradio 5.x 构建，处于 alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多代理 Team 工作流（顺序执行、上下文传递、多种结果组装策略）
- 连接本地 Ollama 实例调用文本与多模态模型，自动列出已安装模型
- 图像字幕/数据集工具：目标模型画像、token 计数、健康审计、快照与回滚
- Sweep 系统实验与 LoRA 测试（经 ComfyUI 或 Forge/A1111 渲染）

## 适用场景

- 为 AI 绘画系统性生成和迭代提示词
- 为 LoRA 微调批量生成与整理训练图像字幕
- 本地多模态模型离线处理图像描述任务

## 场景标签

`提示工程` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L3: ArtAgents is a prototype framework designed for artists, designers, and creators to experiment with LLM-based prompt
> L11: Select predefined agents, load custom agents, or utilize multi-agent "Teams" to generate detailed prompts, descript
> L93: * **Ollama Integration:** Connects to a running Ollama instance to utilize locally served LLMs (text & multimodal) 

## 星数曲线

```mermaid
xychart-beta
    title "sandner-art/ArtAgents 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-23 18 → 2026-12-22 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `114525640afa` · [字段定义](../../DATASET.md)*
