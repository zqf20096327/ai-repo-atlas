# InditexTech/cerbia

⭐ 52 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/InditexTech/cerbia) · [官网](https://inditextech.github.io/cerbia/) · 组织维护

**面向 AI/LLM 管道的模块化威胁检测与守门库**

CerbIA 围绕 AI agent 的输入和输出组装安全门（gate）：一个门加载内容、可选预处理、运行扫描器、聚合风险评分并返回判定，通过 YAML 配置组合加载器、预处理器、扫描器与评分聚合器。提供 cerbia 命令行接口扫描内联文本或文件，可选接入本地 ML、Presidio PII 检测与 ProtectAI 提示注入扫描。README 明确扫描结果是启发式或模型信号而非安全认证，需按自身威胁模型评估并保留纵深防御。需 Python 3.12+，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可配置的管道式安全门：loaders→预处理→scanners→评分聚合→判定
- cerbia CLI 支持扫描内联文本与文件
- 可选集成 Presidio PII 扫描与 ProtectAI 本地提示注入扫描
- 提供 validate/scan 子命令与配置文件校验

## 适用场景

- 为 AI agent 的输入输出加安全检查门
- 检测管道内容中的 PII 与提示注入风险
- 用统一配置和 CLI 扫描文本或文件内容

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8: Security gates for AI agents' inputs and outputs.
> L14: CerbIA composes security gates around AI agents' inputs and outputs. A gate loads
> L24: - Build configurable gates from loaders, preprocessors, scanners, and score aggregators.

## 星数曲线

```mermaid
xychart-beta
    title "InditexTech/cerbia 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 32 --> 53
    line [33, 52, 52]
```

2026-11-07 33 → 2026-12-07 52（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `939a43c689ad` · [字段定义](../../DATASET.md)*
