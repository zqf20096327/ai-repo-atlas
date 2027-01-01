# youngbryan97/aura

⭐ 157 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/youngbryan97/aura) · 个人维护

**在一台 Mac 上运行的自主 AI 系统：自带记忆、目标与推理程序**

Aura 是运行在单台 Apple Silicon Mac 上的 AI 系统研究项目，采用系统本体（而非语言模型）主导的架构：由确定性推理程序解读请求、获取并核验答案，语言模型仅负责读取与对话，并在程序无法处理时兜底。具备跨关机的持久记忆、通过观察学习游戏、鼠标键盘操作应用、在沙箱副本中测试自身代码修复，且所有工具调用经权限系统生成记录。仅支持 macOS Apple Silicon 与 Python 3.12+，README 明示其本地运行时仍处于加固期、可较脆弱，许可为保留所有权利加研究使用授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 系统本体主导架构：语言模型仅在推理程序无法处理时兜底回答
- 跨关机持久记忆与通过观察学习的游戏能力
- 工具调用经权限系统记录，代码修复先在沙箱副本测试
- LoRA 适配器训练-评测-晋升循环，每代进入哈希链账本

## 适用场景

- 在本地 Mac 上研究非 LLM 主导的认知架构
- 复现其预注册的数学/知识任务与 24 项测试
- 研究带权限记录与治理检查的自主 agent 行为

## 场景标签

`Agent 记忆` `GUI 自动化` `模型评测` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L3: Aura is an AI system that runs on one Mac laptop. It has its own memory, its
> L4: own goals, and its own programs for working things out. It uses a language
> L8: it can pick up. In Aura, the system is in charge. When you ask a question,

## 星数曲线

```mermaid
xychart-beta
    title "youngbryan97/aura 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 156 --> 158
    line [157, 157]
```

2026-12-31 157 → 2027-01-01 157（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `5c7d6590ba61` · [字段定义](../../DATASET.md)*
