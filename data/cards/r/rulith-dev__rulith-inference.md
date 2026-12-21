# rulith-dev/rulith-inference

⭐ 65 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/rulith-dev/rulith-inference) · 个人维护 · 中文 README

**在单台 AMD Strix Halo Windows 机器上运行大型 MoE 模型的本地推理服务**

由补丁版 llama.cpp（针对 gfx1151 修改 217 个文件）、管理器与桌面应用组成的本地推理方案：在 Ryzen AI Max+ 395（128 GB 统一内存）上运行 Qwen4-35B-A3B、Qwen3.8-Flash-Next、Mistral 5 Nano 等模型，支持图像输入、工具调用与 MTP 投机解码。服务器在 127.0.0.1:8080 暴露 OpenAI 与 Anthropic 兼容 API，可同时保持八个会话槽位；从 releases 下载安装包即可运行，应用内置模型下载与 SHA-256 校验，也可从源码经 ROCm SDK 构建。另含可选的 Rulith Brain 长期记忆组件，单独许可并带 30 天试用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 补丁版 llama.cpp 引擎，针对 gfx1151 GPU 与指定 MoE 模型改写 217 个文件
- 提供 OpenAI 与 Anthropic 兼容的本地 API（127.0.0.1:8080），可接入 Codex、Claude Code 等编码代理
- 支持 MTP/DFlash 投机解码与多会话槽位，prompt 缓存与可复现配置管理
- 应用内置模型下载、SHA-256 校验、签名验证的自更新机制

## 适用场景

- 在没有独立显卡的 Strix Halo Windows 机器上本地运行大参数 MoE 模型
- 把本地模型接入 Claude Code 或 Codex 等编码代理工作流
- 让多个会话/代理工具共享同一模型而不互相切断上下文

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Rulith Inference is a desktop app and a local server for **Qwen4-35B-A3B**, **Qwen3.8-Flash-Next** (125B parameters,
> L120: While a model is loaded the server answers at `http://127.0.0.1:8080/v1`: OpenAI's Chat Completions and Responses

## 星数曲线

```mermaid
xychart-beta
    title "rulith-dev/rulith-inference 星数(近 9 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-21"]
    y-axis "stars" 55 --> 66
    line [56, 57, 59, 60, 61, 62, 63, 64, 65]
```

2026-11-22 56 → 2026-12-21 65（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1abc45794078` · [字段定义](../../DATASET.md)*
