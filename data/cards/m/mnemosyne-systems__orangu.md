# mnemosyne-systems/orangu

⭐ 60 · Rust · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/mnemosyne-systems/orangu) · [官网](https://mnemosyne-systems.github.io/orangu/) · 组织维护

**本地终端 AI 编程环境：离线代码评审、补丁生成与自研推理服务**

用 Rust 端到端实现的终端编码环境，含三层：终端 UI（orangu）、按需启动/换模型的代理（coordinator）、自研 GGUF 推理服务（orangu-server）。功能覆盖双栏交互式代码评审、置信度评分的 LLM 自动评审、生成补丁、Git 循环与 GitHub/GitLab 操作、Tree-sitter 知识图谱与本地嵌入语义搜索。通过 curl 脚本安装到 ~/.local/bin，亦可从源码编译；运行需下载模型，官方声明离线后无需联网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层全 Rust 栈：终端 UI、模型协调代理、自研 GGUF 推理引擎
- 交互式 /review 与置信度评分的 /auto_review，/create_patch 生成并应用补丁
- 支持 26 个模型家族，覆盖文本、图像（Qwen-Image）、视频（LTX-2.5）、语音（Qwen3-TTS）生成
- CPU/Vulkan/Metal/CUDA/ROCm 硬件加速与多种 GGUF 量化格式

## 适用场景

- 在终端内对合并基线做交互式代码评审并生成补丁
- 离线/隔离环境下运行本地模型的编码助手
- 在单 GPU 显存内自动换模型跑本地推理服务
- 用知识图谱与语义搜索理解大型代码库

## 场景标签

`代码审查` `知识图谱` `语义搜索` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L3: **orangu** is a local, workspace-aware, tool-driven coding environment for your terminal.
> L8: 1. **`orangu`** - Terminal coding environment, review workstation, and tool coordinator.
> L108: - **`/review` (Interactive Review)**: Full-screen two-pane reviewer (diff vs. checklist). Mark files approved/reje

## 星数曲线

```mermaid
xychart-beta
    title "mnemosyne-systems/orangu 星数(近 10 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-22", "2026-11-25", "2026-11-27", "2026-12-02", "2026-12-06"]
    y-axis "stars" 49 --> 62
    line [50, 53, 54, 56, 58, 59, 60, 61, 60, 60]
```

2026-11-06 50 → 2026-12-06 60（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b89cf1479ce8` · [字段定义](../../DATASET.md)*
