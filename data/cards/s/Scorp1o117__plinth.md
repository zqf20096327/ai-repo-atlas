# Scorp1o117/plinth

⭐ 168 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Scorp1o117/plinth) · [官网](https://plinth.sc117.org/) · 个人维护 · 中文 README

**Windows/Linux 桌面端一键运行本地 LLM 并提供 OpenAI 兼容 API**

桌面应用与命令行，面向想在本地运行语言模型的用户：读取 Hugging Face 上 GGUF/safetensors 头部判断硬件能否运行、估算显存并推荐量化档位；下载经 SHA-256 校验、支持断点续传与硬链接去重；自动选择引擎（llama.cpp、Strata、PolyStrata、Basalt）并暴露固定本地地址 /v1 的 OpenAI 兼容 API 及 Anthropic Messages 格式；内置监控（速度、显存、GPU 利用率）与引擎基准测试。支持一键更新与回滚、可选局域网共享与管理页，中英文界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 下载前读取模型头部判断本机可运行性与显存需求
- 固定本地地址的 OpenAI 兼容与 Anthropic Messages 双格式网关
- SHA-256 校验、断点续传与内容寻址硬链接去重
- 内置引擎基准测试与一键更新回滚

## 适用场景

- 在 Windows/Linux 本地一键运行 GGUF 模型
- 给 Cherry Studio、Chatbox、VS Code 等客户端提供统一本地 API 地址
- 下载模型前先判断显存是否够用
- 在局域网内让多台设备共用本机推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L19: Plinth is a desktop app and command line for Windows 10/11 x64 and Linux x86_64 (Ubuntu 24.04+, Debian 13+) that ru
> L31:  One address for every app The port does not change when the model does: OpenAI-compatible on <code>/v1</code>, plu

## 星数曲线

```mermaid
xychart-beta
    title "Scorp1o117/plinth 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 24 --> 181
    line [37, 64, 81, 100, 124, 136, 153, 163, 168]
```

2026-12-10 37 → 2026-12-19 168（+131）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2342a61d5d20` · [字段定义](../../DATASET.md)*
