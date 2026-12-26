# mingzi206-gh/AetherHub

⭐ 152 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/mingzi206-gh/AetherHub) · [官网](https://github.com/mingzi206-gh/AetherHub/releases) · 个人维护 · 中文 README

**把免费云 GPU 与本地硬件统一调度、一键部署开源模型的编排器**

多引擎模型部署与统一网关工具：将 ModelScope/Radeon/Kaggle/Colab 免费云 GPU、本地 NVIDIA/AMD GPU、Apple Silicon 与 SSH 服务器聚合成一个算力池，通过预设或 Hugging Face/ModelScope 链接一键部署模型。对外暴露 127.0.0.1:18090 统一 /v1 网关（OpenAI + Anthropic + Responses + Embeddings/Images/Audio）与本地 MCP 服务器，供编码代理与聊天客户端直接接入。以 uvx/pip 分发，支持桌面、Web 与 headless 三种运行形态；付费 GPU 默认锁定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 5 个免费云 GPU 平台与本地/SSH GPU 成统一算力池
- 统一 /v1 网关覆盖 OpenAI/Anthropic/Responses 多协议
- 内置 8 工具 MCP 服务器，供 AI 代理管理 GPU 部署
- 付费 GPU 默认阻止、环回锁定与密钥脱敏的安全护栏

## 适用场景

- 没有本地 GPU 时用免费云 GPU 跑开源模型
- 给 Claude Code/Cursor 等编码代理配一个本地模型端点
- 在桌面与 headless Linux 之间同步模型部署凭据

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L20: - **Turn Free Cloud GPUs & Your Own Hardware Into One Pool**: Combine free cloud GPUs (**ModelScope 192 GB**, **Rad
> L22: - **One Local Endpoint for Every AI Tool**: Exposes a single `http://127.0.0.1:18090/v1` gateway (OpenAI + Anthropi

## 星数曲线

```mermaid
xychart-beta
    title "mingzi206-gh/AetherHub 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 102
    line [6, 62, 94]
```

2026-12-24 6 → 2026-12-26 94（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1769159efcdd` · [字段定义](../../DATASET.md)*
