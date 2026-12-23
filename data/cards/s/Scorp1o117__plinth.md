# Scorp1o117/plinth

⭐ 205 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Scorp1o117/plinth) · [官网](https://plinth.sc117.org/) · 个人维护 · 中文 README

**给 Windows/Linux 用户的本地 LLM 一键推理与 OpenAI 兼容 API 网关**

Tauri/Rust 桌面应用加命令行，下载 Hugging Face（可选 ModelScope）上的 GGUF/safetensors 模型，先读文件头判断本机硬件能否运行并给出显存与量化建议，再启动内置推理引擎（llama.cpp、Strata、PolyStrata、Basalt，含 CUDA/AMD HIP 构建），在固定的 127.0.0.1:17870 地址提供 OpenAI 兼容与 Anthropic Messages 接口。带每秒采样的速度/显存监视、引擎基准对比、一键可回滚的引擎更新、可选 LAN 共享与管理页。Windows 免管理员安装，Linux 需 glibc 2.39+。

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

- 下载前读取模型头文件判断硬件兼容性与所需显存
- 固定本地地址提供 OpenAI 兼容与 Anthropic Messages API
- 内置引擎基准测试与一键更新/回滚机制
- SHA-256 校验、断点续传与内容寻址硬链接导入

## 适用场景

- 在 Windows/Linux 上一键运行本地模型并通过 API 接入客户端
- 为 Cherry Studio、Chatbox、VS Code、Claude Code 等提供统一本地后端
- 下载前评估模型在本机 GPU 上的可运行性与量化选择
- 在可信局域网内共享模型服务并管理连接设备

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L19: Plinth is a desktop app and command line for Windows 10/11 x64 and Linux x86_64 (Ubuntu 24.04+, Debian 13+) that ru
> L31:  One address for every app The port does not change when the model does: OpenAI-compatible on <code>/v1</code>, plu

## 星数曲线

```mermaid
xychart-beta
    title "Scorp1o117/plinth 星数(近 13 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 21 --> 221
    line [37, 64, 81, 100, 124, 136, 153, 163, 168, 176, 186, 194, 205]
```

2026-12-10 37 → 2026-12-23 205（+168）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6b58c39dcf37` · [字段定义](../../DATASET.md)*
