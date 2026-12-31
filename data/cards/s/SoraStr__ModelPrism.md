# SoraStr/ModelPrism

⭐ 12 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/SoraStr/ModelPrism) · [官网](https://modelprism.ink) · 个人维护 · 中文 README

**基于色彩指纹的 LLM 身份一致性与中转审计工具**

ModelPrism 是构建在 HuePrint 方法之上的无状态 Web 应用：通过 RGB100 颜色偏好几何、正则化 U 统计量能量距离与 999 次置换检验，识别终端端点实际对应的模型并审计其一致性。支持 OpenAI Chat Completions/Responses、Anthropic Messages、Cloudflare Workers AI 等协议，内置覆盖 48 家厂商 221 个模型的参考库，提供两阶段验证（30 次快筛 + 60 次确认）与 A/B 端点对比。统计评分全部在浏览器本地执行，部署目标是 Cloudflare Workers Paid，API 密钥不落盘。局限为公开探测序列可被恶意中转重放。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 221 模型 / 48 厂商的参考指纹库，两阶段独立验证（30+60 次调用）
- 支持 Anthropic 1-bit thinking 签名完整性检查与伪造签名检测
- 同一网关复检与跨厂商对比两种 A/B 模式
- 边缘中继零日志、API 密钥仅存于浏览器内存

## 适用场景

- 核验中转/聚合 API 返回的模型是否与宣称一致
- 排查服务端点是否出现模型漂移或偷换
- 离线演示模式下无 API key 体验完整检测流程
- 对比两个端点是否实际使用同一模型

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L5: **ModelPrism** is the public, stateless web application built on **HuePrint** (*影色舞*) — a black-box LLM identity ver
> L30: - **Supported Protocols**: `auto`, OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, and Cloudflare Wo
> L39:  - The 221-model reference library (`/data/reference-library.json`), prompt battery (`/data/prompts.json`), calibra

## 星数曲线

```mermaid
xychart-beta
    title "SoraStr/ModelPrism 星数(近 8 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 13
    line [4, 7, 8, 9, 10, 11, 12, 12]
```

2026-12-07 4 → 2026-12-31 12（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `58f2b9579100` · [字段定义](../../DATASET.md)*
