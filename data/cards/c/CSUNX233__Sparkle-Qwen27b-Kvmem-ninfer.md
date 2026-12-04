# CSUNX233/Sparkle-Qwen27b-Kvmem-ninfer

⭐ 116 · C++ · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/CSUNX233/Sparkle-Qwen27b-Kvmem-ninfer) · 个人维护 · 中文 README

**在12GB笔记本GPU上运行27B本地Agent的推理栈**

面向本地代码/文件/网页任务构建的 27B Agent 运行栈：NInfer 引擎配合 KVMem 将长历史 KV 驻留 Host RAM 并按检索调入 GPU，MTP3 推测解码减少 decode 步数，缓存守卫减少重复预填充；上层 dsh 网页 Agent 与可选 Pmod 桌面端（Tauri+Vue）提供对话、显存监控和 OpenAI 兼容网关。源码以 git clone+setup.ps1 安装，也提供 Windows x64/sm120a 引擎附件；维护者仅在 RTX 5070 Ti Laptop 12GB 上验证，其他架构需自行构建，256K 上下文未完成满容量验收。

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

- KVMem 分层 KV：长历史存 Host RAM，按检索结果调入 GPU
- MTP3 推测解码与缓存守卫减少重复预填充
- dsh Agent 提供编辑前校验、多动作账本与状态卡
- 可选 Pmod 桌面端提供对话、显存监控与 OpenAI 兼容网关

## 适用场景

- 在 12GB 显存的笔记本 GPU 上本地跑 27B 模型的代码/文件/网页 Agent 任务
- 需要长上下文（约 200K token）文档处理而不想重复预填充
- 本地部署带 OpenAI 兼容接口的推理服务

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: |**这是什么？**|一个面向本地代码/文件/网页任务的 27B Agent 运行栈：NInfer 引擎 + KVMem 长历史 + MTP3 + dsh 网页 / Pmod 桌面界面。|
> L189: 请求 → dsh Agent / 工具 → 缓存守卫 → NInfer 引擎

## 星数曲线

```mermaid
xychart-beta
    title "CSUNX233/Sparkle-Qwen27b-Kvmem-ninfer 星数(近 17 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 92 --> 118
    line [94, 96, 97, 99, 101, 102, 103, 104, 106, 107, 108, 111, 113, 114, 115, 116, 116]
```

2026-11-11 94 → 2026-12-04 116（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c76f78e3d954` · [字段定义](../../DATASET.md)*
