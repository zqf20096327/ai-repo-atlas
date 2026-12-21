# Miracleofwinds/macflash

⭐ 19 · Objective-C++ · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Miracleofwinds/macflash) · [官网](https://miracleofwinds.github.io/macflash/) · 个人维护 · 中文 README

**在 24GB Apple Silicon Mac 上本地运行 Qwen4-35B-A3B**

基于 llama.cpp 的推理引擎扩展：将常用 MoE 专家权重常驻 Metal 缓存，其余专家按需从 SSD 读取，从而在 24GB 统一内存的 Mac 上运行约 32GB 的 Qwen4-35B-A3B GGUF 模型，支持最长 256K 上下文与原生 MTP-3 推测解码。提供 Python 启动器封装 doctor/install/plan/run/serve/bench 等子命令，并暴露 OpenAI 兼容 API 与浏览器聊天页面。目前仅 Qwen4-35B-A3B UD-IQ4_XS 在 24GB M4 Pro 上做过实测；服务默认仅监听本机且无身份验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SSD offloading：常用 MoE 专家常驻 Metal，其余按需从 SSD 读取
- 支持 256K 上下文与原生 MTP-3 推测解码，按统一内存自动生成配置方案
- 提供 OpenAI 兼容本地 API（默认端口 8080）与浏览器聊天界面
- 自动配置/预览/校准/测速等子命令覆盖使用全流程

## 适用场景

- 在 24GB 内存的 Mac 上本地运行 30B 级 MoE 模型
- 给本地编程助手或浏览器应用接一个 OpenAI 兼容的本地推理服务
- 在长文档场景下处理 20 万+ token 的输入窗口

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **在 24 GB 内存的 Mac 上本地运行千问 Qwen4-35B-A3B。** 实测的 GGUF 模型约占 32 GB 磁盘空间。MacFlash 基于 llama.cpp，把常用的 MoE 专家留在 Metal 缓存里，其余
> L58: ## 本地服务（OpenAI 兼容 API）
> L135: **Run Qwen4-35B-A3B locally on a 24 GB Mac.** The tested GGUF takes 32 GB on disk. MacFlash extends llama.cpp to c

## 星数曲线

```mermaid
xychart-beta
    title "Miracleofwinds/macflash 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 14 --> 20
    line [15, 17, 19]
```

2026-12-18 15 → 2026-12-21 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8d0ad076c2d0` · [字段定义](../../DATASET.md)*
