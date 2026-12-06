# appleweiping/ExAnte

⭐ 117 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/appleweiping/ExAnte) · 个人维护 · 中文 README

**预注册优先的 AI 科研 agent：先锁定预测再验证证据**

ExAnte 是一个以预注册为先的自主科研 agent 框架，围绕'先定证伪标准再看数据'的三阶段循环构建：从文献验证的异常矛盾生成假说；将预测、最小效应、分析方案与 kill criteria 以 SHA-256 锁定进哈希链日志；再从原始逐 seed 观测重算统计量、给出确定性判定，并按 L0–L4 证据等级约束报告措辞。面向使用 LLM agent 做科学发现的研究者，限制在于统计仅用 Python 标准库实现、外部摄入结果证据等级封顶 L3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预测与分析方案在任何结果存在前 SHA-256 锁定并记录于哈希链日志
- 每个预测得到确定性判定（refuted/corroborated 等），统计从原始观测重算
- 报告逐句 lint，措辞不得超过证据等级允许范围
- 支持 Anthropic/OpenAI/DeepSeek/OpenRouter/Ollama 等按角色配置模型

## 适用场景

- 让科研 agent 产出的论文符合预注册与可复现要求
- 对自主科研系统中的 claim inflation 做机械约束
- 验证一次实验运行的日志链、锁定与报告（exante verify）

## 场景标签

`Agent 框架` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L20: ExAnte (Latin *ex ante*, "before the event") runs a three-stage loop:
> L83: - 🔌 **Bring your own models.** Anthropic, OpenAI, DeepSeek, OpenRouter, Ollama or any


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6078244fa9db` · [字段定义](../../DATASET.md)*
