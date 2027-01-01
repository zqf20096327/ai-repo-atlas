# Hearmeman24/ComfyUI-MiniMaxRefPack

⭐ 57 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Hearmeman24/ComfyUI-MiniMaxRefPack) · [官网](https://hearmemanai.com/runpod-templates/minimax-h3/) · 个人维护

**ComfyUI 节点包：管理 MiniMax H3 参考素材并自动写提示词**

面向 ComfyUI 用户的 MiniMax H3 Reference-to-Video 配套节点包。节点自带上传 UI 管理图像、视频、音频参考素材，20 个输出一次性接入核心节点，无需 loader 节点连线；内置 VLM 自动提示词功能，按 MiniMax H3 要求的六段格式生成 prompt，支持 openrouter、本地 OpenAI 兼容服务器、纯透传三种 prompt_provider。提供配置导出/导入实现跨安装迁移，附带 debug 输出展示完整请求，另含 MiniMax H3 Image 编辑版参考管理节点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 节点内上传/预览/管理参考素材，20 个输出一次接线
- VLM 自动按六段格式生成 MiniMax H3 提示词
- Local LLM 按钮扫描本机 1234/11434/8080/8000 等端口自动填配置
- 配置导出为 JSON，可在任意安装/容器间恢复

## 适用场景

- 在 ComfyUI 中使用 MiniMax H3 生成参考引导视频
- 本地部署多模态模型自动撰写视频提示词且素材不出本机
- 跨机器迁移完整的 MiniMax 参考工作流配置

## 场景标签

`视频生成` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: One node that manages every reference for **MiniMax H3 Reference to Video**, writes the prompt for you, and saves th
> L17: - **Auto prompting.** A multimodal model looks at your references, reads your direction text, and writes a full Min
> L18: - **Run it on your own machine.** `prompt_provider: local` points the prompt writer at any OpenAI-compatible server

## 星数曲线

```mermaid
xychart-beta
    title "Hearmeman24/ComfyUI-MiniMaxRefPack 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 46 --> 58
    line [47, 48, 49, 51, 56, 57]
```

2026-12-18 47 → 2027-01-01 57（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `be852d823a17` · [字段定义](../../DATASET.md)*
