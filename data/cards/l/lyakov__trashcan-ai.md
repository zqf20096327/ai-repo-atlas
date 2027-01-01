# lyakov/trashcan-ai

⭐ 4 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/lyakov/trashcan-ai) · 个人维护

**把 2013 Mac Pro 改造成家用本地 LLM 助手的完整搭建指南**

记录在 2013 Mac Pro（双 FirePro D700）上运行 Omarchy Linux 与 llama.cpp 的完整过程：通过 Vulkan 驱动双 GPU、tensor split 切分模型层、按 fast/code/quality 分层调度 Qwen 模型，并附带遥测面板与会议纪要流水线（引用逐条由脚本校验归属）。面向想复刻同款硬件搭建的用户，按 Phase 0-13 的指南文档推进，仓库同时作为机器构建配置的记录；作者注明推理速度慢于付费服务且会出错。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llama.cpp 经 Vulkan 运行在双 FirePro D700（各 6 GB），tensor split 分层加载
- 三级模型分层（Qwen3.5-4B/9B、Qwen4-35B-A3B with MTP）按用途路由
- 纪要流水线：每条决定/行动/风险带引文，脚本校验说话人归属（98-100% 核验）
- 遥测面板展示上下文占用、MTP 接受率与请求日志

## 适用场景

- 把闲置的旧 Mac Pro 改造成局域网自托管 AI 服务器
- 在家处理文档问答、代码辅助且数据不出本机
- 把会议记录或邮件串转成带引用溯源的纪要

## 场景标签

`文档问答` `教程课程` · 领域:知识与检索

## 证据(README 行号)

> L7: This project turns a 2013 Mac Pro, the computer people call the "trash can", into a private AI assistant. You type a
> L17: A 2013 Mac Pro ("trash can", MacPro6,1) repurposed as a local LLM machine running Omarchy Linux, with llama.cpp on 
> L19: **Use:** desktop and LAN model server, powered on when needed. Workloads: best-possible answer quality, document Q&

## 星数曲线

```mermaid
xychart-beta
    title "lyakov/trashcan-ai 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-01 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `54e7d2bc6862` · [字段定义](../../DATASET.md)*
