# Moloch-AI/llm-api-benchmark

⭐ 18 · Python · MIT · 推送 2026-11-18 · [GitHub](https://github.com/Moloch-AI/llm-api-benchmark) · [官网](https://molochai.dev/?utm_source=github&utm_medium=oss&utm_campaign=llm-api-benchmark) · 组织维护

**开发者用的 OpenAI 兼容 LLM API 延迟/吞吐/成本基准测试工具**

从客户端侧测量 OpenAI 兼容端点的性能工具：报告 TTFT、TTFC、端到端延迟、输出 tokens/s、按类型的错误率、用户自填价格的成本，以及工具调用的结构合规性。附 22 项一致性测试套件，识别被接受但被静默忽略的参数；带版本化数据集（core-v1/tools-v1）、预算与请求上限控制、95% bootstrap 区间的端点比较，输出 JSON/CSV/Markdown/离线 HTML 报告。密钥仅从环境变量读取并脱敏。目前未发布 PyPI，需从 GitHub 安装，要求 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 流式与非流式分别测量 TTFT 与 TTFC，区分推理模型
- 22 项一致性测试识别被静默忽略的 OpenAI 参数，输出 JUnit XML 可作 CI 门禁
- 版本化数据集（core-v1 八个负载、tools-v1 四个工具调用负载）与固定种子
- 请求上限、可选美元预算、dry-run 与大运行确认的运行前约束

## 适用场景

- 上线前比较多个 LLM 端点的延迟、吞吐与错误率分布
- 检测自建或网关端点对 OpenAI 参数的真实支持情况
- 在 CI 中作为一致性测试门禁
- 离线跑合成 demo 了解报告格式（无需 key 与网络）

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L19: and local servers. It is a measurement tool for comparing endpoints from the client's side. It is
> L54: - **Conformance suite.** `llm-bench conformance` runs 22 tests (21 small requests) for model
> L213: Other providers work through `openai-compatible` with their own `base_url`. The maintainers have

## 星数曲线

```mermaid
xychart-beta
    title "Moloch-AI/llm-api-benchmark 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-15", "2027-01-02"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-12-04 17 → 2027-01-02 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `79d87b8b90ef` · [字段定义](../../DATASET.md)*
