# dadwritestech/LlamaForge

⭐ 138 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/dadwritestech/LlamaForge) · [官网](https://dadwritestech.github.io/LlamaForge/) · 个人维护

**本地 llama.cpp 服务器的浏览器控制面板，管理模型与显存**

一个面向本地 LLM 推理的控制面板：安装并驱动官方 llama.cpp 的 llama-server 路由器，编辑其 models.ini；加载前按真实 GGUF 头部估算模型显存占用，提供每模型全部 llama-server 参数编辑、一键更新 llama.cpp 版本、多模型并行加载与 GPU 规划。自带聊天界面、TTS、盲测 Arena、本地 Embers agent（引用逐字核验）。本身不运行模型，后端仅依赖 Python 标准库。Windows+NVIDIA 为测试最充分路径，Linux/macOS 实机使用较少。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 加载前基于真实 GGUF 头部给出显存适配评级（FITS/TIGHT/CPU OFFLOAD）
- Auto-Forge 实测组合自动寻找最快推理配置并写入 models.ini，支持一键撤销
- 复用 Ollama 已下载模型文件，不重复下载
- 提供 OpenAI 与 Anthropic 兼容 API、MCP server 与 agent skill

## 适用场景

- 在自家 GPU 上管理多个本地模型的加载、参数与显存分配
- 为新模型架构第一时间跑上最新 llama.cpp 官方构建
- 为 Open WebUI、SillyTavern、Claude Code 等客户端提供本地推理端点
- 下载前判断某个 GGUF 模型能否装进自己的显卡

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L35: LlamaForge runs no models itself. It installs and drives llama.cpp's own `llama-server` router and
> L44: update their bundled engine. LlamaForge runs the **official llama.cpp release itself** (or
> L98: Anything that speaks the OpenAI API (Open WebUI, SillyTavern, Continue, Cline, Aider, the OpenAI SDKs) works agains

## 星数曲线

```mermaid
xychart-beta
    title "dadwritestech/LlamaForge 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 127 --> 139
    line [128, 129, 130, 131, 132, 134, 136, 137, 138, 138]
```

2026-11-25 128 → 2026-12-24 138（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `a9ce13a9e472` · [字段定义](../../DATASET.md)*
