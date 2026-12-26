# Scorp1o117/plinth

⭐ 228 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Scorp1o117/plinth) · [官网](https://plinth.sc117.org/) · 个人维护 · 中文 README

**Windows/Linux 桌面工具：一键在本地运行 Hugging Face 模型并提供 OpenAI 兼容 API**

Plinth 提供桌面应用与命令行两种形态，用于在本地运行语言模型：读取 GGUF/safetensors 头部判断硬件兼容性与显存需求，下载模型文件并校验 SHA-256，启动推理引擎，并在固定地址 http://127.0.0.1:17870/v1 提供 OpenAI 兼容 API 与 Anthropic Messages 格式。内置监控面板展示速度、显存与 GPU 利用率，支持一键更新/回滚引擎、多实例网关与嵌入实例。限制：同一时间只运行一个模型（切换/实例模式除外），Linux 对 Strata 与 Basalt 引擎为尽力支持。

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

- 下载前读取模型头部判断本机可否运行及所需显存/量化档位
- 固定本地端口的 OpenAI 兼容 API，另支持 Anthropic Messages 格式
- SHA-256 下载校验、内容寻址硬链接导入与可回滚的引擎更新
- 多实例网关模式支持多模型并行与 /v1/embeddings

## 适用场景

- 在 Windows/Linux 上不经命令行配置直接运行本地 GGUF 模型
- 为 Cherry Studio、Chatbox、VS Code、Open WebUI 等客户端提供统一本地 API 地址
- 用内置基准测试在本机比较不同推理引擎的表现
- 通过局域网共享让同一网络内的设备访问本地模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L19: Plinth is a desktop app and command line for Windows 10/11 x64 and Linux x86_64 (Ubuntu 24.04+, Debian 13+) that ru
> L27:  Check the fit before the download Plinth reads GGUF and safetensors headers straight from Hugging Face and says wh
> L76: **OpenAI-compatible** (Cherry Studio, Chatbox, VS Code, Open WebUI, the OpenAI SDKs):

## 星数曲线

```mermaid
xychart-beta
    title "Scorp1o117/plinth 星数(近 16 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 18 --> 247
    line [37, 64, 81, 100, 124, 136, 153, 163, 168, 176, 186, 194, 205, 214, 222, 228]
```

2026-12-10 37 → 2026-12-26 228（+191）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8052a1ee7b10` · [字段定义](../../DATASET.md)*
