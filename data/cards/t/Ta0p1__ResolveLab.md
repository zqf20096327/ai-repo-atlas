# Ta0p1/ResolveLab

⭐ 104 · Python · MIT · 推送 2026-11-09 · [GitHub](https://github.com/Ta0p1/ResolveLab) · 个人维护 · 中文 README

**带副作用评分的故障注入工具环境：评测与后训练 LLM agent**

围绕一个真实 HTTP 票务服务（CaseDesk）构建的 agent 评测与训练环境：服务注入分页近似命中、If-Match 412、Retry-After 429、提交后 502 等故障，评分器从服务器状态、提交日志与读取版本判定回合结果，而非采信 agent 自述。环境同时提供可重放验证的教师标注，产出 DAgger 训练数据；研究先注册后运行，测试输入与权重哈希锁定，可离线复跑审计。Quick start 无 GPU、无 API key，复现训练实验需一块 8 GB GPU。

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

- 从服务器状态/提交日志做副作用评分，写错记录、重复提交、假成功均判失败
- 研究注册、输入哈希锁定、已发布回合可无 GPU 重放
- 提供 CaseDeskEnv RL 环境（reset/step、稀疏可验证奖励）与 resolvelab CLI
- 已发布 Qwen3-0.6B/1.7B + LoRA 的 BC 与 DAgger 对比研究及方言迁移研究

## 适用场景

- 评测工具调用 agent 在故障注入下的实际系统行为
- 为后训练生成重放验证的 DAgger/BC 数据
- 在 held-out API 方言上测 agent 技能是否迁移
- 把 CaseDeskEnv 当 RL 环境训练策略

## 场景标签

`模型评测` `微调` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L18: that hid a lost acknowledgement. ResolveLab runs agents against a real HTTP service that
> L91: ## Quick start (no GPU, no API key)
> L140: Every model sees the study's prompt, demonstration and tool contract; reports and traces use

## 星数曲线

```mermaid
xychart-beta
    title "Ta0p1/ResolveLab 星数(近 8 点)"
    x-axis ["2026-10-26", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-08", "2026-11-29"]
    y-axis "stars" 4 --> 115
    line [13, 33, 41, 51, 80, 106, 104, 104]
```

2026-10-26 13 → 2026-11-29 104（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f4086641d935` · [字段定义](../../DATASET.md)*
