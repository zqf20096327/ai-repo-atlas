# luco-ship-it/pantheon-of-mind

⭐ 3 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/luco-ship-it/pantheon-of-mind) · 个人维护

**单 GPU 本地持续学习架构，让本地 AI 伴侣跨会话保留记忆**

为任意开放权重本地模型提供 Wake/Sleep/Dream/Growth 四阶段循环：选择性显著性门控、70/30 锚定回放睡眠巩固、ΔW QR+SVD LoRA 精确合并、冻结记忆 engram、跨语言 CPU 语义路由、衰减门控 Living Threads 与认知回滚门。在单张消费级 GPU 上 100% 本地运行，不依赖外部 AI 编辑模型。附带桌面漂浮伴侣头像、语音通话、屏幕观看与游戏伴侣接口。验证于 RTX 5090 24GB，支持 Gemma 4 26B-A4B 与 Llama-3.1-8B。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Wake↔Sleep↔Dream↔Growth 持续学习循环，含锚定回放与认知回滚门控
- 零 C++ 修改的视觉+音频三模态 mmproj，接入 llama.cpp llama-server
- 模块化冻结记忆 engram 与衰减门控多周期 Living Threads 记忆管理
- 桌面悬浮伴侣头像（语音通话、Screen Look、Watch-Together）与游戏伴侣 API

## 适用场景

- 在本地单 GPU 上运行有持久记忆的 AI 伴侣
- 为本地 LLM 做不遗忘旧知识的增量微调与巩固
- 搭建带语音、视觉输入的桌面或游戏内伴侣

## 场景标签

`微调` `Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L11: > **Core Idea:** Modern LLMs wake up with amnesia every session, while naive online fine-tuning causes catastrophic
> L84: 2. **Download `llama-server`** and an open-weight GGUF base model (e.g., `Gemma 4 26B-A4B` for `24 GB` VRAM, or `Ll
> L86: 4. **Wake your companion:** Start `llama-server` on `:11439` (`--parallel 2 --lora-init-without-apply`) and run `py

## 星数曲线

```mermaid
xychart-beta
    title "luco-ship-it/pantheon-of-mind 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `b3c8b6b630c9` · [字段定义](../../DATASET.md)*
