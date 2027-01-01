# khang99kl/garak

⭐ 10 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/khang99kl/garak) · [官网](https://khang99kl.github.io/garak/) · 个人维护

**对 LLM 应用做漏洞探测的安全扫描工具**

garak 是一个 LLM 漏洞扫描器，内置 190+ 探针，针对模型端点运行越狱、提示注入、数据泄露、幻觉、毒性、错误信息等测试，并按严重程度记录每次命中；支持静态、动态与自适应探针混合，目标可以是裸模型或带防护栏与工具的完整应用。以 git clone 源码方式获取，通过 python -m 运行，探针以插件形式可扩展，不需要 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 190+ 探针覆盖越狱、提示注入、数据泄露等类别
- 每次命中记录严重程度评分
- 探针以插件形式支持扩展
- 无需 GPU，直接调用指定端点

## 适用场景

- 上线前检测 LLM 应用是否可被越狱或注入
- 扫描模型端点的数据泄露与幻觉风险
- 为自定义探针扩展安全测试场景

## 场景标签

`网络安全` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: **LLM vulnerability scanner — probes for jailbreaks, prompt injection and data leakage**
> L20: It runs a probe library against a model endpoint — jailbreak attempts, prompt injection, data leakage, hallucinatio

## 星数曲线

```mermaid
xychart-beta
    title "khang99kl/garak 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 12
    line [11, 10, 10]
```

2026-12-28 11 → 2027-01-01 10（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6f2eb5b54645` · [字段定义](../../DATASET.md)*
