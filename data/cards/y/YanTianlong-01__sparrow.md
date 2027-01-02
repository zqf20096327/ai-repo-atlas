# YanTianlong-01/sparrow

⭐ 30 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/YanTianlong-01/sparrow) · 个人维护 · 中文 README

**在 16GB Apple Silicon Mac 上本地运行 Qwen4-35B-A3B 的低内存推理引擎与 Web UI**

基于 paperniuk/splash 1.9.3-m1 派生的本地推理引擎，附带零依赖 Web 控制与聊天面板（默认英文、一键切换中文）。通过 7424M 内存预算、MoE 专家缓存与 SSD 持久化缓存等机制，在 16GB 统一内存 Mac 上运行 Qwen4-35B-A3B（GGUF 量化 + DFlash2 draft），README 记录的峰值内存为 5.67–6.79 GB，支持 96K–256K 上下文。提供 OpenAI 与 Anthropic 兼容 API，可对接多类 agent 客户端。提供 macOS dmg 桌面应用、预编译 tarball 与源码构建三种安装方式，M1/M2 支持标记为 Beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 低内存预算下运行 35B MoE 模型，README 记录峰值 RAM 5.67–6.79 GB
- 支持 96K–256K 上下文与 --persistent-cache 快速会话恢复（约 1.0 秒）
- 提供 OpenAI 与 Anthropic 兼容 API 及一键 agent harness 配置
- dmg 桌面应用 / 预编译 tarball / 源码构建三种安装方式

## 适用场景

- 在 16GB MacBook 上同时保留浏览器与 IDE 并运行 35B 本地模型
- 为 Claude Code、Codex、Cursor 等客户端提供本地 OpenAI/Anthropic 兼容后端
- 以 Hugging Face ID 自动下载或使用本地 GGUF 文件加载模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: **Sparrow** is a low-memory local inference engine and Web UI specifically engineered for running **`Qwen4-35B-A3B`
> L94: ### 2.5 CLI Direct Serve (OpenAI & Anthropic Compatible API)
> L44:  - **Apple Silicon M1 / M2 (Apple7/8) — *Beta / Experimental***: Supported in the exact same universal binary and `

## 星数曲线

```mermaid
xychart-beta
    title "YanTianlong-01/sparrow 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 32
    line [5, 10, 30, 30]
```

2026-12-30 5 → 2027-01-02 30（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c69b712c8306` · [字段定义](../../DATASET.md)*
