# CSUNX233/Sparkle-Qwen27b-Kvmem-ninfer

⭐ 115 · C++ · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/CSUNX233/Sparkle-Qwen27b-Kvmem-ninfer) · 个人维护 · 中文 README

**在 12GB 笔记本 GPU 上运行 27B 本地 Agent 的完整部署栈**

面向本地代码/文件/网页任务提供一套 27B Agent 运行栈：NInfer 推理引擎（EXL3/GGUF）、KVMem 将长历史 KV 驻留 Host RAM 按检索调入 GPU、MTP 推测解码、缓存守卫减少重复预填充，并附带 dsh 网页 Agent 与可选 Pmod 桌面端（含 OpenAI 兼容网关）。README 给出源码安装与预编译引擎附件两条路径，维护者直接验证的硬件为 RTX 5070 Ti Laptop 12GB / Windows；未完成满 256K 验收，30/40 系显卡需自行构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- KVMem 分层 KV：长历史存 Host RAM，按检索结果调入 GPU
- MTP3 推测解码与 `--prefill-chunk 512` 分块 prefill（+33.1% 实测）
- dsh Agent 工作台：编辑前校验、多动作账本、状态卡、网页/搜索/浏览器
- 可选 Pmod 桌面端（Tauri 2 + Vue 3.5），提供对话、显存监控与 OpenAI 兼容网关

## 适用场景

- 在 12GB 显存的笔记本上跑 27B 模型的本地代码/文件 Agent 任务
- 本地长上下文（10 万+ token）文档处理与检索续接
- 离线环境下通过 dsh 网页使用 Agent 与浏览器工具

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **在 12GB 笔记本显卡上运行 27B 本地 Agent**
> L24: |**这是什么？**|一个面向本地代码/文件/网页任务的 27B Agent 运行栈：NInfer 引擎（EXL3 + GGUF）+ KVMem 长历史 + MTP + dsh 网页 / Pmod 桌面界面。|
> L110: 需要 **Node.js 24+**、**VC++ x64 运行库**、兼容 CUDA 13 的 NVIDIA 驱动，以及一个含 MTP 的 v3 `.ninfer` 模型（模型下载与转换见 模型来源与转换）。

## 星数曲线

```mermaid
xychart-beta
    title "CSUNX233/Sparkle-Qwen27b-Kvmem-ninfer 星数(近 17 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15"]
    y-axis "stars" 101 --> 119
    line [102, 103, 104, 106, 107, 108, 111, 113, 114, 115, 116, 118, 117, 115, 116, 115, 115]
```

2026-11-16 102 → 2026-12-15 115（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e38105375b20` · [字段定义](../../DATASET.md)*
