# rulith-dev/rulith-inference

⭐ 69 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/rulith-dev/rulith-inference) · 组织维护 · 中文 README

**AMD Strix Halo 单机本地运行 125B MoE 模型的桌面应用与服务**

面向 Windows + Ryzen AI Max+ 395（Radeon 8060S/gfx1151/128GB 统一内存）的本地推理套件，含安装包、补丁版 llama.cpp 引擎（217 个文件改动）与管理器。应用自行从 Hugging Face 下载模型并校验 SHA-256，内置聊天窗口，同时在 127.0.0.1:8080 暴露 OpenAI 与 Anthropic 兼容 API，支持 MTP 投机解码、图像输入、工具调用与八会话并发槽位。仅支持 Windows 11 与 gfx1151，其他 GPU 上模型不加载；Linux 无安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 补丁版 llama.cpp 引擎，针对 gfx1151 编写专家内核与稀疏注意力
- OpenAI Chat Completions/Responses 与 Anthropic Messages API 本地服务
- MTP/DFlash 投机解码，模型文件 SHA-256 校验与自动更新签名验证
- EXL3 量化文件重打包与驱动草案头，KL 散度等量化质量指标公开

## 适用场景

- 在一台 Strix Halo 机器上离线运行 125B MoE 大模型
- 为 Codex、Claude Code 等编码 Agent 提供本地推理后端
- 同一长系统提示下并发运行多个 Agent 会话
- 带图像输入的多模态本地聊天

## 场景标签

`推理引擎` `模型量化` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: Rulith Inference is a desktop app and a local server for **Qwen4-35B-A3B**, **Qwen3.8-Flash-Next** (125B parameters,
> L8: app downloads the model itself and serves it to its own chat window and to any OpenAI- or Anthropic-compatible
> L9: client, coding agents included. Underneath is llama.cpp with 217 files changed for this GPU and these models.

## 星数曲线

```mermaid
xychart-beta
    title "rulith-dev/rulith-inference 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 60 --> 69
    line [61, 62, 63, 64, 65, 67, 68, 68]
```

2026-12-03 61 → 2027-01-02 68（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d6519b132b9b` · [字段定义](../../DATASET.md)*
