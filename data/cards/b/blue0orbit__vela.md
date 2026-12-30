# blue0orbit/vela

⭐ 3 · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/blue0orbit/vela) · [官网](https://x.com/blue0orbit) · 组织维护

**让 Windows 用户在自己的 PC 上本地运行大型开源模型**

面向 Windows 的本地大模型运行程序：在浏览器中聊天，并通过一个本地 OpenAI- 和 Anthropic 风格的 API 地址供其他应用（编码代理、聊天应用、脚本）调用。自有引擎需 NVIDIA RTX 20 系列及更新显卡，其他配置走 llama.cpp 路径；支持单机多显卡（含 eGPU）与最多 8 台 PC 组网协同，可从 Hugging Face 下载模型或加载本地 GGUF 文件。无账户、无云服务。限制：安装包未经代码签名，手机共享聊天未加密，部分模型标注 Untested。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 OpenAI- 和 Anthropic 风格 API 地址，供其他应用接入
- 最多 8 台 PC 组网，各自运行/复制/分担模型
- 从 Hugging Face 下载模型并校验文件，或加载本地 GGUF
- 自有 RTX 引擎之外提供 llama.cpp 路径覆盖 AMD/Intel/无显卡 PC

## 适用场景

- 在没有云服务的前提下在本机与开源大模型对话
- 让编码代理和脚本通过本地 API 地址调用模型
- 用多台家里闲置 PC 组网分担模型推理

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: BlueOrbit Vela runs large AI language models on your own Windows PC. One PC is enough, and several of your PCs can w
> L13: through one local, OpenAI-compatible address. There is no account and no cloud service: everything runs on your PCs
> L50:  (`http://127.0.0.1:<port>`, OpenAI- and Anthropic-style APIs, with a key per app).

## 星数曲线

```mermaid
xychart-beta
    title "blue0orbit/vela 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2d6133e79657` · [字段定义](../../DATASET.md)*
