# Scorp1o117/plinth

⭐ 153 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Scorp1o117/plinth) · [官网](https://plinth.sc117.org/) · 个人维护 · 中文 README

**给 Windows/Linux 用户一键运行本地 LLM 并提供固定 OpenAI 兼容地址**

桌面应用加命令行工具：从 Hugging Face 读取模型头判断本机能否运行（下载前给出显存与量化建议），下载并校验 GGUF/safetensors 文件，按显卡型号在四个推理引擎（llama.cpp、Strata、PolyStrata、Basalt）中选一个启动，对外提供固定端口的 OpenAI 兼容 API 与 Anthropic Messages 端点。附带实时监控（速度/显存/GPU 利用率）、内置基准测试、一键引擎更新与回滚。Windows 安装器免管理员权限，Linux 提供 deb 与 AppImage；界面支持英文与简体中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 下载前读取 Hugging Face 模型头判断本机适配性与显存需求
- 按显卡类别在四个引擎中自动推荐，--engine 可覆盖
- 固定本地 API 地址（OpenAI 兼容 /v1 与 Anthropic Messages）
- SHA-256 校验、断点续传与内容寻址硬链接导入已有模型

## 适用场景

- 在 Windows/Linux 桌面上一键运行本地大模型
- 给 Cherry Studio、Chatbox、Claude Code 等客户端提供统一本地 API 地址
- 按本机显卡自动选择合适的推理引擎与量化版本
- 为脚本与编码类 agent 提供 JSON 输出的 CLI 控制

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L19: Plinth is a desktop app and command line for Windows 10/11 x64 and Linux x86_64 (Ubuntu 24.04+, Debian 13+) that ru
> L107: All four engines are listed and start like any other; nothing is bundled in the installer. Each build is downloade
> L137: `plinth.exe` ships next to the app on Windows (`%LOCALAPPDATA%\Plinth` by default; Settings has "Add plinth to my 

## 星数曲线

```mermaid
xychart-beta
    title "Scorp1o117/plinth 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 26 --> 164
    line [37, 64, 81, 100, 124, 136, 153]
```

2026-12-10 37 → 2026-12-17 153（+116）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `0a6325e8b19d` · [字段定义](../../DATASET.md)*
