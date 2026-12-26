# nemke82/vast-serve

⭐ 3 · Shell · MIT · 推送 2026-12-21 · [GitHub](https://github.com/nemke82/vast-serve) · [官网](https://nemke82.github.io/vast-serve/) · 个人维护

**在 vast.ai 租用 GPU 上跑 321B 模型并提供 OpenAI/Anthropic 兼容端点**

vast-serve 是一组脚本与指南，用于配置在 vast.ai 租用的 GPU 实例：检查磁盘/VRAM/CPU/RAM，安装推理引擎，下载模型，启动服务器并通过 SSH 隧道开放到本地 http://127.0.0.1:18300。提供 OpenAI 与 Anthropic 兼容 API 及 web UI，模型服务器不暴露到公网。支持 Project Maya（EXL3）与 llama.cpp（GGUF）两种引擎，支持断线重连续跑、`./stop.sh` 停止确认。实测在 4× RTX 3090 上 GLM-5.3-Flash 321B 达 70-78 tokens/s。依赖用户自行租用实例并承担费用，模型无审查且部分 drafter 仅限非商业使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令完成硬件检查、引擎构建、模型下载与服务器启动
- OpenAI 与 Anthropic 兼容 API 加 web UI，仅通过 SSH 隧道本地访问
- Project Maya（EXL3+DFlash2）与 llama.cpp（GGUF）双引擎
- 断线重连跳过已完成步骤；stop 后经 vast.ai 实例列表确认停止

## 适用场景

- 在租用 GPU 上运行 321B 大模型供 Claude Code、Codex 等编码工具调用
- 没有自有高端 GPU 时按小时费用获取大模型推理能力
- 通过 OpenAI 兼容端点接入本地工具链

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: vast-serve sets up an instance you've rented: it checks the hardware, installs the engine, downloads the model, sta
> L31: - **OpenAI and Anthropic APIs, plus a web UI**, on your own machine through SSH. The model server isn't open to the
> L37: - **Two engines.** Project Maya for GLM-5.3-Flash (EXL3 with DFlash2 drafting)

## 星数曲线

```mermaid
xychart-beta
    title "nemke82/vast-serve 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c67b54d9b45f` · [字段定义](../../DATASET.md)*
