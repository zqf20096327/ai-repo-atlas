# tianma-if/zhaoming

⭐ 16 · TypeScript · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/tianma-if/zhaoming) · [官网](https://zhaoming.app) · 个人维护 · 中文 README

**开源 AI 命理工作台：排盘计算加 LLM 流式解读**

以 Web 工作台形式提供中国传统命理的排盘与解读：支持八字（真太阳时、大运、十神、神煞）、紫微斗数 4×4 空心环宫盘、奇门遁甲/太乙神数/大六壬、六爻、梅花易数与称骨，每个系统均配实时 AI 流式解读。技术栈为 Next.js + React + TypeScript + Bun，使用 lunar-typescript 与 iztro 排盘，经 Vercel AI SDK 接入 OpenAI 兼容 Provider（默认 OpenRouter）。部署需配置数据库（Neon Postgres）、Better Auth 与 LLM 密钥，属需自行搭建的 SaaS 项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六大命理系统排盘，全部配实时 AI 流式解读
- 八字含真太阳时校正、大运、十神、神煞、五行分析
- 排盘引擎使用 lunar-typescript 与 iztro
- 通过 Vercel AI SDK 接入 OpenAI 兼容 Provider

## 适用场景

- 自己部署一个无广告的八字/紫微排盘网站
- 输入生辰后获得排盘与 AI 流式命理解读
- 用六爻或梅花易数起卦并查看体用分析

## 场景标签

 · 领域:传统文化/娱乐应用

## 证据(README 行号)

> L11: `Zhaoming` is a **fully open-source, ad-free** modern AI workbench for traditional Chinese metaphysics charting and
> L19: Charting and calculation across six traditional systems, all paired with real-time AI streaming interpretations:
> L67: - **AI**: `Vercel AI SDK 6` · `OpenAI-compatible Provider` (configured for `OpenRouter` by default)

## 星数曲线

```mermaid
xychart-beta
    title "tianma-if/zhaoming 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-18", "2026-12-21", "2026-12-27"]
    y-axis "stars" 11 --> 17
    line [12, 13, 15, 16, 16]
```

2026-11-28 12 → 2026-12-27 16（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ca1215ddcdf1` · [字段定义](../../DATASET.md)*
