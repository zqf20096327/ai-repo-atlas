# Ta0p1/ResolveLab

⭐ 104 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Ta0p1/ResolveLab) · 个人维护 · 中文 README

**给 LLM agent 注入故障并按副作用评分的评测与后训练环境**

ResolveLab 提供带故障注入的 HTTP 工具环境：在真实服务（FastAPI）上模拟 502、412、429、403 等故障，并从服务器状态、提交日志与读取版本对 agent 的每轮操作评分（重复写入、假成功、未读新版本均判失败）。用于评测工具调用 agent，也可通过教师标注（回放验证的 DAgger 数据）生成训练数据。以 PyPI 包分发，含 CLI 与 CaseDesk 基准，脚本化运行无需模型、GPU 或 API key，支持 pytest 与 CI 集成。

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

- 真实 HTTP 服务上的故障注入：502/412/429/403、近失记录、并发操作员等
- 副作用评分：从服务器状态与提交日志判定，而非采信 agent 自述
- 教师标签经回放验证，可生成 DAgger 训练数据用于后训练
- 研究注册、输入哈希锁定、已发布 episode 可本地离线回放审计

## 适用场景

- 测试我的 agent 在 502 后是否会安全重试而不重复退款
- 用 DAgger 数据做 Qwen3 + LoRA 后训练并对比行为克隆
- 在 CI 中对 agent 跑隔离测试套件并输出 JSON/JUnit 报告

## 场景标签

`模型评测` `微调` · 领域:评测与运维

## 证据(README 行号)

> L3: **Would your agent refund twice after a 502?** ResolveLab injects failures into HTTP
> L94: that hid a lost acknowledgement. ResolveLab runs agents against a real HTTP service that
> L229: Transformers (`hf:`), Ollama, OpenAI-compatible servers, DeepSeek and Claude are supported.

## 星数曲线

```mermaid
xychart-beta
    title "Ta0p1/ResolveLab 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 103 --> 105
    line [104, 104]
```

2026-11-26 104 → 2026-12-25 104（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b991cc0a4c57` · [字段定义](../../DATASET.md)*
