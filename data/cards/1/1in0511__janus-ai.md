# 1in0511/janus-ai

⭐ 6 · Rust · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/1in0511/janus-ai) · 个人维护 · 中文 README

**基于重建帧上下文架构的桌面 AI agent 应用**

Rust 编写的跨平台桌面 agent 应用（egui/eframe GUI），围绕 rebuilt-frame 上下文机制组织对话：每次调用前重新装配有界帧（当前请求、最近两轮交换、早期请求索引与工具轮次），历史原文完整保留在本地，不做压缩摘要；通过 recall 引用或逐行检索找回原始记录，并利用前缀稳定与每会话缓存键命中 provider 提示缓存。数据（会话、设置、API key）存储于本地 state.sqlite3。提供三平台安装包，也可从源码运行（Rust 1.85+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次调用前重建有界上下文帧，不做压缩、不丢原文
- 历史原文本地留存，recall 可按引用取回或全文检索
- 前缀稳定设计配合每会话缓存键，命中 provider 提示缓存
- 提供 macOS/Windows/Linux 安装包与源码构建方式

## 适用场景

- 在桌面端进行长对话而不依赖上下文压缩摘要
- 需要随时找回早期原始请求与工具结果的工作流
- 希望会话数据与 API key 完全存储在本地的用户

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  Desktop agent built on a rebuilt-frame context architecture: bounded context, lossless history, no compaction.
> L18: - **Rebuilt, not appended**: the model never sees an ever-growing transcript. Before every call it gets a freshly a

## 星数曲线

```mermaid
xychart-beta
    title "1in0511/janus-ai 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-10"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-03 6 → 2026-12-10 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `90126b11bf11` · [字段定义](../../DATASET.md)*
