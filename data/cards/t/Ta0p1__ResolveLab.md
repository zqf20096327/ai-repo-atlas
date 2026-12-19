# Ta0p1/ResolveLab

⭐ 104 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Ta0p1/ResolveLab) · 个人维护 · 中文 README

**故障注入的 agent 评测与后训练环境：从服务端状态给 LLM agent 评分**

向真实 HTTP 服务注入故障（412/429/502/403 等），让工具调用型 agent 在其中执行任务，并从服务端状态、提交日志和读取版本进行副作用评分，不采信 agent 自述。同一环境提供经重放验证的教师标注，可生成 DAgger/行为克隆训练数据，并暴露 RL 环境 API。附注册式研究协议、哈希锁定的可复现审计脚本与 pytest/GitHub Actions 集成。面向 agent 评测研究者与后训练实验者；评测自用模型无需 GPU，复现训练需一块 8 GB GPU。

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

- 故障注入 HTTP 服务 + 从服务端状态的副作用评分（冗余提交、错误记录、假成功均判失败）
- 重放验证的教师标注可生成 DAgger 训练数据，并暴露 CaseDeskEnv RL 环境 API
- 研究预注册、输入哈希锁定，发布的 episode 可在无 GPU 下重放与全量审计
- 支持本地 Transformers、Ollama、OpenAI 兼容服务器与 Claude 作为被评测模型

## 适用场景

- 测试我的 agent 在 502 后会不会重复提交退款
- 为自己的模型跑故障注入基准并对比已注册研究的口径
- 用可验证教师标签做 DAgger 后训练实验
- 在 CI 中以 pytest 方式回归测试 agent 行为

## 场景标签

`模型评测` `微调` · 领域:评测与运维

## 证据(README 行号)

> L55: that hid a lost acknowledgement. ResolveLab runs agents against a real HTTP service that
> L179: Transformers (`hf:`), Ollama, any OpenAI-compatible server and Claude are supported.
> L206: **As an RL environment:** `CaseDeskEnv` exposes the same service step by step

## 星数曲线

```mermaid
xychart-beta
    title "Ta0p1/ResolveLab 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 103 --> 105
    line [104, 104]
```

2026-11-20 104 → 2026-12-19 104（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c31e08cc19ba` · [字段定义](../../DATASET.md)*
