# InditexTech/cerbia

⭐ 52 · Python · Apache-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/InditexTech/cerbia) · [官网](https://inditextech.github.io/cerbia/) · 组织维护

**为 AI agent 输入输出配置安全门禁的检测库**

CerbIA 是一个面向 AI 与 LLM 流水线的模块化威胁检测 Python 库：通过由 loader、预处理器、多层去混淆、扫描器和评分聚合器组成的可配置管道，对 AI agent 的输入与输出内容执行扫描并返回放行/拦截判定。提供 cerbia 命令行接口，可选集成本地 ML 分类器、Presidio PII 检测与 ProtectAI 提示注入扫描。要求 Python 3.12+，README 明确说明扫描结果是启发式或模型信号，非安全认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 由 loaders/preprocessors/scanners/聚合器组成的可配置安全门禁管道
- cerbia CLI 支持扫描内联文本与文件
- 可选本地 ML、Presidio PII、ProtectAI 提示注入集成
- 多层去混淆预处理

## 适用场景

- 为 AI agent 的输入输出加一层内容安全检查
- 检测流水线文本中的 PII 与提示注入风险
- 用 YAML 配置组合扫描器并聚合阻断评分

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8: Security gates for AI agents' inputs and outputs.
> L14: CerbIA composes security gates around AI agents' inputs and outputs. A gate loads
> L25: - Scan inline text or files through the `cerbia` command-line interface.

## 星数曲线

```mermaid
xychart-beta
    title "InditexTech/cerbia 星数(近 5 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-12-01"]
    y-axis "stars" 32 --> 53
    line [33, 42, 33, 52, 52]
```

2026-10-29 33 → 2026-12-01 52（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a4825a1b9695` · [字段定义](../../DATASET.md)*
