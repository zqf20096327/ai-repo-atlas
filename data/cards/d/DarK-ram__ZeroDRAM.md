# DarK-ram/ZeroDRAM

⭐ 4 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/DarK-ram/ZeroDRAM) · [官网](https://github.com/zerodram/zerodram) · 个人维护

**低内存运行大语言模型的本地推理程序，附带 Mac 应用**

一个用 C++ 编写的本地 LLM 推理程序与 macOS 应用：将 Qwen4 35B、DeepSeek V4 Flash、gpt-oss 20B 等原始模型压缩后从磁盘流式读取，在 2–8 GB 内存下运行，内存上限只影响速度不改变输出。支持图片理解、PDF 与办公文档读取、基于 DuckDuckGo/Wikipedia 的联网检索、最多约一百万 token 的长对话（旧内容落盘并自动摘要）。提供 Mac 应用与 Linux 预编译程序，源码构建需 C++20 编译器，支持 Apple 神经引擎、x86-64 与 NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Qwen4 35B 可在 4 GB 甚至 2 GB 内存运行，内存上限不影响答案
- 支持图片理解、多格式文档读取与联网检索（DuckDuckGo/Wikipedia）
- 长对话落盘加密存储并自动摘要，支持约 104 万 token
- Apple 硅神经引擎加速长文本读取，可选低温功耗控制

## 适用场景

- 在没有独立显卡、内存有限的个人电脑上本地运行大模型
- 离线阅读长 PDF/文档并向其提问
- 对隐私敏感的本地聊天与联网检索问答

## 场景标签

`聊天机器人` `模型量化` · 领域:对话与助手

## 证据(README 行号)

> L5: **Qwen4 35B, a chat model with 35 billion weights, in 4 GB of memory, or in 2. DeepSeek V4 Flash, with 284 billion, 
> L17: is less than 5 MB of C++ without dependencies.
> L45: git clone https://github.com/andreaaaaaaaaa11111/ZeroDRAM && cd ZeroDRAM && ./build.sh

## 星数曲线

```mermaid
xychart-beta
    title "DarK-ram/ZeroDRAM 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-30 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `a5ffe87387fb` · [字段定义](../../DATASET.md)*
