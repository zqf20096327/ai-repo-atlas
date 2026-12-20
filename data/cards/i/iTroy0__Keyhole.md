# iTroy0/Keyhole

⭐ 21 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/iTroy0/Keyhole) · 个人维护

**在 16GB AMD GPU 上运行超大 MoE 模型的推理引擎**

用 Rust 编写的 MoE 模型推理引擎：将专家权重分层放置于 VRAM、锁定 RAM 与 NVMe SSD，GPU 算注意力与显存内专家、CPU 用 AVX-512/AVX2 内核算 RAM 中专家，配合模型自带 drafting head 的投机采样。自带应用负责下载（SHA-256 校验）、启动引擎并在文件夹内对话工作；另可经 serve.sh 暴露 OpenAI/Anthropic 兼容 API 供任意客户端使用。目前仅在 Windows 11 + 单块 16GB AMD 卡 + 32GB 内存 + NVMe SSD 配置下验证，单请求运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家按使用频率分布于 VRAM/RAM/SSD 并随对话动态换位
- drafting head 投机采样且不改变输出文本（KL 约 1e-9 的精确门控）
- 自带应用下载模型、启动引擎并提供文件夹内代理工作台
- 通过本地端点提供 OpenAI 与 Anthropic 兼容 API，支持流式与工具调用

## 适用场景

- 在 16GB 显存的 AMD 显卡上本地运行 30B+ 级 MoE 模型
- 让模型在指定文件夹内读写并构建页面
- 用 Claude Code 或任意 OpenAI/Anthropic 客户端连接本地模型

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: Keyhole is an inference engine written from scratch in Rust for mixture-of-experts models bigger than the GPU. On a
> L113: - **Any OpenAI or Anthropic client**: `bash serve.sh qwen4-35b-iq4xs` serves both APIs at `http://127.0.0.1:8080/v

## 星数曲线

```mermaid
xychart-beta
    title "iTroy0/Keyhole 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 4 --> 22
    line [5, 6, 8, 10, 19, 20, 21]
```

2026-12-10 5 → 2026-12-20 21（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `3818d4a8262e` · [字段定义](../../DATASET.md)*
