# mingzi206-gh/AetherHub

⭐ 194 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/mingzi206-gh/AetherHub) · [官网](https://github.com/mingzi206-gh/AetherHub/releases) · 个人维护 · 中文 README

**把免费云 GPU 与本地硬件统一编排部署开源模型，提供统一 API 网关**

一个跨平台 AI 算力编排与模型部署工具：将 ModelScope、Radeon Cloud、Kaggle、Colab 等免费云 GPU 与本地 NVIDIA/AMD GPU、Apple Silicon、SSH 服务器合并为一个算力池，支持一键部署 Hugging Face/ModelScope 模型或本地 .gguf 文件，并暴露统一的 OpenAI/Anthropic/Responses 格式 /v1 网关与本地 MCP 服务器。通过 PyPI 安装或 Windows 独立包运行，提供桌面、Web UI 与无头 CLI 三种形态；凭据仅本地加密存储，付费 GPU 默认锁定。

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

- 聚合 5 类云 GPU 平台与本地硬件为一个算力池，按 VRAM 能力申请 GPU
- 暴露 http://127.0.0.1:18090/v1 统一网关（OpenAI/Anthropic/Responses 格式）与本地 MCP 服务器（13 个工具）
- Warm Lease v2 租约机制：热复用、防抖冷却、滑动空闲与硬 TTL 释放
- 凭据仅本地加密存储（Windows DPAPI 等），MCP 输出自动脱敏

## 适用场景

- 没有本地 GPU 时用免费云 GPU 部署开源模型
- 让 Claude Code、Cursor 等编码工具通过统一网关调用自部署模型
- 在 headless Linux 服务器上以 CLI 管理云 GPU 租用与推理服务

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L20: - **Turn Free Cloud GPUs & Your Own Hardware Into One Pool**: Combine free cloud GPUs (**ModelScope 192 GB**, **Rad
> L24: - **One Local Endpoint for Every AI Tool**: Exposes a single `http://127.0.0.1:18090/v1` gateway (OpenAI + Anthropi

## 星数曲线

```mermaid
xychart-beta
    title "mingzi206-gh/AetherHub 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 211
    line [6, 62, 94, 152, 164, 177, 190, 193, 193]
```

2026-12-24 6 → 2027-01-02 193（+187）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c65aa1f64c39` · [字段定义](../../DATASET.md)*
