# anthropics/FlashProve

⭐ 1,345 · Lean · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/anthropics/FlashProve) · 组织维护

**AI 推理零知识证明的研究原型：验证回复是否来自所承诺的模型**

面向语言模型服务的零知识证明研究原型：服务方可用证明向客户表明回复接近预先承诺的权重，且权重保持保密。流程分索引、承诺、证明、验证四步：vLLM 负责生成回复，GPU 批量证明每条回复的分数，客户端验证无需 GPU，可在命令行数秒或用 Lean 数分钟完成。提供五条体验路线，README 面向编码 agent 撰写。声明为研究发布，不维护、不接受贡献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四步机制：索引、承诺、证明、验证，权重在证明中保密
- 客户端验证无需 GPU，命令行数秒或 Lean 数分钟
- 提供五条体验路线，从玩具示例到八卡 H100 全尺寸证明
- Lean 4 验证器在随机预言模型下有形式化可靠性证明

## 适用场景

- 验证模型服务回复是否接近已承诺的权重
- 在无 GPU 的机器上验证证明文件
- 按 README 指引让编码 agent 完成各路线的构建与运行

## 场景标签

 · 领域:密码学/AI 推理验证

## 证据(README 行号)

> L3: Version 0.20.0 · Released as research: it isn't maintained, and takes no contributions · Apache 2.0, with exceptions
> L9: Whoever serves a language model can show how near each reply lies to weights fixed ahead. The proofs are built to ke
> L13: - **Prove.** vLLM writes the replies. GPUs prove a score for each, in batches: how far its tokens lie from the mode

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/FlashProve 星数(近 20 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1065 --> 1370
    line [1090, 1091, 1096, 1105, 1107, 1109, 1112, 1115, 1121, 1125, 1127, 1128, 1131, 1132, 1134, 1162, 1306, 1319, 1338, 1345]
```

2026-11-24 1,090 → 2026-12-23 1,345（+255）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0c043d32dbb6` · [字段定义](../../DATASET.md)*
