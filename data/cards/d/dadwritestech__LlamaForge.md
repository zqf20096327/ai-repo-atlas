# dadwritestech/LlamaForge

⭐ 137 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/dadwritestech/LlamaForge) · [官网](https://dadwritestech.github.io/LlamaForge/) · 个人维护 · 中文 README

**llama.cpp 的浏览器控制面板：管理模型加载与 GPU 显存适配**

面向本地运行 LLM 的用户，LlamaForge 本身不运行模型，而是安装并驱动 llama.cpp 官方的 llama-server 路由，代为编辑其 models.ini。功能覆盖：按 GPU 实测显示模型显存占用并在加载前判断是否装得下、逐模型编辑全部 llama-server 启动参数、一键更新/回滚 llama.cpp 构建、多模型并行加载、Auto-Forge 实测调参、Hugging Face GGUF 下载与适配评级、本地 TTS、盲测 Arena 与本地 Embers agent。后端依赖为零（Python stdlib），通过浏览器使用，可选桌面预览版。早期预览阶段，Windows+NVIDIA 是测试最充分的路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 加载前按实测显存占用给出模型适配判定（FITS/TIGHT/CPU OFFLOAD）
- 暴露 llama-server 全部启动参数（当前构建 200+），可保存预设与启动配置
- Auto-Forge 在本机 GPU 上实测并写入最优配置，支持一键撤销
- 复用已下载的 Ollama 模型文件，在 llama.cpp 上原位运行，不重新下载

## 适用场景

- 在一块或多块 GPU 上挑选并加载合适的 GGUF 模型对话
- 微调每个模型的 llama-server 参数并对比速度
- 为 Open WebUI、SillyTavern、Continue 等客户端提供 OpenAI 兼容本地端点
- 通过 MCP 让 Claude Code 等编码 agent 加载/卸载本地模型

## 场景标签

`聊天机器人` `语音合成` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L35: LlamaForge runs no models itself. It installs and drives llama.cpp's own `llama-server` router and
> L95: Anything that speaks the OpenAI API (Open WebUI, SillyTavern, Continue, Cline, Aider, the OpenAI SDKs) works agains

## 星数曲线

```mermaid
xychart-beta
    title "dadwritestech/LlamaForge 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-22"]
    y-axis "stars" 127 --> 138
    line [128, 129, 130, 131, 132, 134, 136, 137]
```

2026-11-23 128 → 2026-12-22 137（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `67c1f30f0e79` · [字段定义](../../DATASET.md)*
