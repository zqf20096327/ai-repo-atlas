# CSUNX233/Sparkle-Qwen27b-Kvmem-ninfer

⭐ 113 · C++ · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/CSUNX233/Sparkle-Qwen27b-Kvmem-ninfer) · 个人维护 · 中文 README

**12GB 笔记本 GPU 运行 27B 本地 Agent 的部署栈**

面向 RTX 5070 Ti Laptop 12GB 等设备的 27B 本地 Agent 运行栈，包含 NInfer 推理引擎、KVMem 分层 KV（长历史存于 Host RAM，按检索调入 GPU）、MTP3 推测解码、dsh Agent 工作台与搜索/浏览器功能，并提供 Tauri 桌面前端 Pmod。README 给出 Windows 源码安装脚本与预编译引擎附件，附显存、长上下文与工具/JSON 回归实测数据，并明确 256K 逻辑上下文未完成满验收、预编译仅覆盖 Windows x64/sm120a 等限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- KVMem 将长历史 KV 存 Host RAM，按检索结果调入 GPU 页
- MTP3 用 3 个 draft token 做推测解码
- dsh Agent 提供编辑前校验、多动作账本与状态卡
- Pmod 桌面端提供对话、显存监控与 OpenAI 兼容网关

## 适用场景

- 在 12GB 笔记本显卡上跑 27B 本地代码/文件/网页 Agent
- 处理超长文档或长会话历史而不重复预填充
- 需要 OpenAI 兼容网关接入本地模型

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **在 12GB 笔记本显卡上运行 27B 本地 Agent**
> L24: |**这是什么？**|一个面向本地代码/文件/网页任务的 27B Agent 运行栈：NInfer 引擎 + KVMem 长历史 + MTP3 + dsh 网页 / Pmod 桌面界面。|

## 星数曲线

```mermaid
xychart-beta
    title "CSUNX233/Sparkle-Qwen27b-Kvmem-ninfer 星数(近 13 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29"]
    y-axis "stars" 93 --> 114
    line [94, 96, 97, 99, 101, 102, 103, 104, 106, 107, 108, 111, 113]
```

2026-11-11 94 → 2026-11-29 113（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `8bf84d436234` · [字段定义](../../DATASET.md)*
