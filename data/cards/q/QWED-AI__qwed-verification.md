# QWED-AI/qwed-verification

⭐ 81 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/QWED-AI/qwed-verification) · [官网](https://docs.qwedai.tech) · 组织维护

**面向 LLM/AI Agent 输出的确定性验证层：放行前先核验**

以 Apache-2.0 开源的验证基础设施，在输出进入生产执行前用确定性引擎核验 LLM 输出、工具调用、代码、schema 与 agent 状态：Math/Logic/SQL/Code/Schema 等证明引擎配合 9 个策略守卫，设计为 fail-closed（无法核验即不判定为已验证）。以 Python 库、CLI、自托管 API、Docker 镜像运行，附 TypeScript/Go/Rust SDK；结果含 status 与 admission 双字段并携带 SHA-256 proof_ref。限制：自然语言/逻辑路由依赖配置的 LLM 做翻译且该翻译本身不被核验；覆盖范围受引擎能力约束。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个引擎 + 9 个策略守卫，确定性判定与 fail-closed 设计
- 结果带 proof_ref（SHA-256 承诺）与独立的 admission 决定
- 以 Python 库/CLI/API/Docker 多形态自托管运行，附 TS/Go/Rust SDK
- Symbolic 引擎仅在无网络 Docker 沙箱中执行被分析代码

## 适用场景

- 在 Agent 调用工具或执行 SQL 前拦截破坏性语句
- 对 LLM 生成的数学/逻辑声明做可复现核验
- 守住文件访问、配置泄密、数据外发等安全边界

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: QWED is an open-source (Apache-2.0) verification layer that checks claims in LLM and AI-agent output with determini
> L153: QWED has 13 engines and 9 policy guards. What an engine may claim depends on its tier (details).

## 星数曲线

```mermaid
xychart-beta
    title "QWED-AI/qwed-verification 星数(近 11 点)"
    x-axis ["2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-26", "2026-11-27", "2026-12-03"]
    y-axis "stars" 59 --> 83
    line [63, 64, 61, 64, 73, 77, 78, 79, 80, 81, 81]
```

2026-10-31 63 → 2026-12-03 81（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9b6172c9fa36` · [字段定义](../../DATASET.md)*
