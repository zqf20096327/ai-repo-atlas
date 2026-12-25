# Micrinf/micrinf

⭐ 5 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Micrinf/micrinf) · [官网](https://micrinf.github.io) · 组织维护 · 中文 README

**在 Apple M5 Mac 上本地运行 Qwen 模型的 Rust+Metal 轻量推理运行时**

用 Rust 编写的本地 LLM 运行时，附带 Mac 应用与兼容 OpenAI/Anthropic API 的服务器，面向在 Apple M5+ Mac 或 NVIDIA Linux 机器上本地运行 Qwen4-35B-A3B 的用户。机制包括：Mac 端 Metal 内核与 DFlash 2 投机解码、按实测误差分层的混合位宽量化（2.5/3.8/5.2-bit，发布 KLD 与任务准确率）、Linux 端显存/RAM/SSD 三级专家权重卸载、400K 上下文与共享前缀的并发请求。限制：仅支持文本输入，范围限定韩语与英语，Mac 仅支持 M5+（M4 及更早待支持）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Mac 端 Metal 内核 + DFlash 2 投机解码，32 GB M5 上 64–75 tok/s，约 5 秒启动
- 分层量化：按专家张量实测误差分配位宽，发布 KLD-11 与基准分数
- Linux CUDA 引擎的显存/RAM/SSD 三级专家卸载，兼容 OpenAI/Anthropic API
- 400K 上下文（默认 64K），最多 4 个并发请求并共享提示前缀

## 适用场景

- 在 32 GB M5 MacBook 上本地运行 35B 级 MoE 模型聊天与编码
- 接 Claude Code 或 Zed 做本地编码代理，不产生 API 账单
- 在 RTX 30xx Linux 机器上以 Docker 部署本地推理服务器
- 针对韩语场景做本地 LLM 输出语言控制

## 场景标签

`编码 Agent` `模型量化` · 领域:编码与开发

## 证据(README 行号)

> L5:  A lightweight, fast runtime for local LLMs.
> L19: - **A lightweight, fast local LLM runtime.** A minimal runtime written in Rust · 7–38 MB of runtime, a Docker image
> L169: - **Connect coding tools.** Set up Claude Code and Zed in the app. Other clients can use the OpenAI- and Anthropic

## 星数曲线

```mermaid
xychart-beta
    title "Micrinf/micrinf 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-16 3 → 2026-12-25 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `35a6e9b47b8a` · [字段定义](../../DATASET.md)*
