# Sigmanih/SigmaStudioAI

⭐ 14 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/Sigmanih/SigmaStudioAI) · 个人维护

**本地 AI 工作台：统一编排本地/云端模型、agent 与 MCP 工具**

模块化 AI 工作区，将本地硬件组织为可扩展的 AI 开发环境。核心由 React 19 前端、FastAPI 内核与 C++/PyTorch 推理引擎 SigmaEngine 组成，支持从 Hugging Face/GGUF 下载模型、流式对话、多 GPU 层分片与内存 GGUF 量化、Unsloth QLoRA 微调、12 个 MCP 服务器工具执行与沙箱化代码运行。可选模块（图像/语音/智能家居等）按需热加载。首次启动自动安装依赖，提供 pytest 测试套件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一模型与供应商抽象层，本地权重与 OpenAI/Claude/Gemini/DeepSeek/Groq/Ollama 路由互通
- SigmaEngine 多 GPU 层分片、RAM 卸载、Apple Metal 与内存 GGUF 量化（Q4/Q5/Q8）
- 12 个 MCP 服务器（终端/网页/邮件/IoT 等）与 AST 沙箱安全机制
- Unsloth QLoRA/PEFT 本地微调与硬件基准测试（tokens/s、TTFT、VRAM）

## 适用场景

- 在本地工作站或树莓派上私有运行开源 LLM
- 编排多 agent 工作流并调试 MCP 工具服务器
- 对本机 GPU 上的小模型做 QLoRA 微调与基准测试
- 通过 Home Assistant 桥接控制智能家居设备

## 场景标签

`多智能体` `微调` `推理引擎` `模型量化` · 领域:Agent 开发

## 证据(README 行号)

> L36: **SigmaStudioAI** is a modular AI workspace that turns local hardware into an extensible AI development environment
> L51: SigmaStudioAI is engineered around a clean architectural separation between the **workspace orchestrator** and the 
> L55: |**SigmaStudioAI**|**AI workspace and orchestration environment** built around the watertight Sigma Kernel. Provide

## 星数曲线

```mermaid
xychart-beta
    title "Sigmanih/SigmaStudioAI 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-24", "2026-12-30"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-01 13 → 2026-12-30 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `32ad7e7e28a8` · [字段定义](../../DATASET.md)*
