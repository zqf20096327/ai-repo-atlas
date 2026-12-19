# mintesnot-teshome/llm-verify

⭐ 56 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/mintesnot-teshome/llm-verify) · 个人维护

**检测 LLM API 是否真实提供所声称模型的取证工具**

向待检 API 端点发送 36 个固定取证提示（身份、能力、指纹三类），从模型自述身份、API 报告的 model 字段、计费 token 数、回答风格与可信参考模型的比对等维度收集欺诈信号，输出 FRAUD_DETECTED/SUSPICIOUS 等判定，并可保存可分享的参考文件供后续比对。面向需要核验 API 转售商是否暗中替换更便宜模型的用户。提供 CLI 与 FastAPI 服务端两种运行方式；README 声明尚无 PyPI 包，需 Python 3.12+ 从源码安装，且每次完整检查按端点计费 36 次请求。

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

- 36 个取证提示的三套检测套件（identity/capability/fingerprint）
- 输入 token 计数比对：同一模型分词结果一致，可识别隐藏系统提示或不同模型
- 参考文件机制：从官方 API 录制一次，之后无需官方 key 即可比对
- 退出码 0-3 设计，可直接用于脚本与 CI

## 适用场景

- 核验转售商提供的"Claude"端点是否实际由更便宜模型应答
- CI 中对自用 LLM 端点做周期性欺诈信号检测
- 录制官方 API 参考文件后离线比对第三方端点

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: **Check whether an LLM API serves the model it claims to.** LLM Verify sends a fixed set of
> L47: A full check sends **36 requests per model** (10 identity, 14 capability and 12 fingerprint
> L196: The same checks are available over HTTP, with saved reports and background jobs.

## 星数曲线

```mermaid
xychart-beta
    title "mintesnot-teshome/llm-verify 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-29", "2026-12-04", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 46 --> 57
    line [47, 48, 49, 50, 52, 53, 54, 56, 56]
```

2026-11-20 47 → 2026-12-19 56（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `dfdb8d740201` · [字段定义](../../DATASET.md)*
