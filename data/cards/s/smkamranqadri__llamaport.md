# smkamranqadri/llamaport

⭐ 10 · Rust · MIT · 推送 2026-10-15 · [GitHub](https://github.com/smkamranqadri/llamaport) · 个人维护

**macOS 图形界面：运行与下载本地 GGUF 模型并管理 llama-server**

包装 llama-server 的 macOS 应用（Tauri/Rust 构建）：从模型目录读取 GGUF 头部列出量化与上下文长度，展示完整启动命令后运行模型，并对进程、端口、健康端点与真实 chat completion 做测试报告。支持从 Hugging Face 下载 GGUF，四路 ranged 连接断点续传、sha256 校验；Discover 页按 GPU 可用内存自动选择量化。仅 macOS，不捆绑 llama.cpp，需另行安装 llama-server；未签名 beta，首次启动需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取 GGUF 头部显示真实量化、上下文长度与 MoE 结构
- 四路 ranged 连接下载，断点续传并做 sha256 校验
- 启动前按 GPU 可用内存推算权重与 KV-cache 占用
- Test model 对运行中服务器执行健康检查与真实 chat completion

## 适用场景

- 不想反复手改 llama-server 命令行参数的本地模型使用者
- 下载十几 GB 的 GGUF 文件时需要可靠断点续传
- 在 Hugging Face 上按自己 Mac 的显存挑合适的量化版本

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A small macOS app for running and downloading local GGUF models. It wraps
> L17: People already running llama.cpp locally who are tired of two specific things:

## 星数曲线

```mermaid
xychart-beta
    title "smkamranqadri/llamaport 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `3118a51cfc8e` · [字段定义](../../DATASET.md)*
