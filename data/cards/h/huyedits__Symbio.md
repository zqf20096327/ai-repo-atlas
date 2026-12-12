# huyedits/Symbio

⭐ 34 · Python · Apache-2.0 · 推送 2026-11-21 · [GitHub](https://github.com/huyedits/Symbio) · 个人维护

**在 Mac 本地自我微调的 AI agent，把纠正变为训练样本并自动回滚退化结果**

运行于 Apple silicon Mac 的本地 agent：检测用户对回答的纠正，转为训练样本，累积后在本地执行 LoRA 微调；每次微调前有 golden-set 基线与内存预检，微调后重新评分，回归即自动回滚适配器。工具含沙箱 shell/Python、浏览器、桌面控制、文件与定时任务，发送/删除类操作需用户批准。数据与权重保留在本机，无云推理。限制：仅支持 Apple silicon（树内 CUDA 后端未实测），14B 模型需 24GB 内存，沙箱非安全边界，单人项目且许多功能为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纠正→训练样本→LoRA 微调→回归检测→自动回滚的完整本地训练闭环
- 技能系统：Markdown 写流程，训练专属 worker 适配器，三方对比评估
- 失败工具调用后的成功恢复也被捕获为训练样本
- 适配器 Merkle 根密封校验，OOM 可恢复日志等训练安全机制

## 适用场景

- 让本地 agent 通过我的日常纠正持续改进
- 为特定任务训练专属技能适配器并量化对比
- 在无云依赖、无遥测的环境下运行个人自动化 agent

## 场景标签

`微调` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **A local agent that fine-tunes itself on your corrections — and rolls back the runs that made it worse.**
> L25: Symbio turns corrections into training data. When enough pile up, it runs a
> L30: you correct it ─► mistake note ─► training sample ─► LoRA fine-tune

## 星数曲线

```mermaid
xychart-beta
    title "huyedits/Symbio 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-10", "2026-12-12"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-13 33 → 2026-12-12 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `fe6ecdde10b5` · [字段定义](../../DATASET.md)*
