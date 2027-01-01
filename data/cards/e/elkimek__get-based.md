# elkimek/get-based

⭐ 174 · TypeScript · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/elkimek/get-based) · [官网](https://getbased.health) · 个人维护

**本地优先的个人健康数据仪表盘，可选 AI 分析**

开源、本地优先的健康仪表盘 PWA：将化验报告、原始 DNA、可穿戴设备数据、光照暴露、生活方式记录整合进浏览器工作区，提供趋势图、计算标记物和 Biology Scores，无需注册账号。健康数据默认存于浏览器本地存储，支持口令保护、加密同步与分享。AI 分析为可选项，支持多种服务路径与本地 OpenAI 兼容服务器；普通追踪功能无需 AI 即可使用。明确声明为健康自学工具而非医疗器械。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 导入化验报告与原始 DNA 数据，生成趋势与 Biology Scores
- 本地优先：健康记录默认存于浏览器，无需账号
- 可选 AI 分析，支持远程服务与本地 OpenAI 兼容服务器
- 支持 Vercel/Cloudflare 一键自部署与本地 Node.js 运行

## 适用场景

- 集中管理自己的化验报告、DNA 与可穿戴数据
- 自托管一个不外传健康数据的私人健康面板
- 用 AI 可选地对健康记录提出解释性问题

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **getbased** is an open-source, local-first health dashboard. Bring labs, DNA,
> L22: - Ask optional AI questions using selected health context, your documents and interpretive lenses. Voice can run on
> L60: Normal tracking works without AI. Supported AI paths include PPQ, Routstr,

## 星数曲线

```mermaid
xychart-beta
    title "elkimek/get-based 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2026-12-15", "2026-12-22", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 168 --> 175
    line [170, 169, 170, 171, 172, 173, 174, 174]
```

2026-12-03 170 → 2027-01-01 174（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b14d90023faa` · [字段定义](../../DATASET.md)*
