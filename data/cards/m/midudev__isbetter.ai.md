# midudev/isbetter.ai

⭐ 65 · TypeScript · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/midudev/isbetter.ai) · [官网](https://isbetter.ai) · 个人维护

**在浏览器中盲测对比多个 AI 模型输出的对决式竞技场**

一个 bring-your-own-keys 的模型对比工具：同一 prompt 发给最多 6 个模型，逐流式显示回答，提供原始输出、抽取代码与沙箱实时预览三种视图，并统计总耗时、首 token 时间、生成速度、token 数与成本。支持盲评模式、可分享的对战链接、本地历史。另含站点部分：Google 登录的盲对决投票、Bradley–Terry 排行榜与录制目录，部署在 Cloudflare Workers/D1/R2，需 Node ≥24 与 pnpm。API key 仅存浏览器 localStorage。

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

- 同一 prompt 同时跑最多 6 个模型，流式对比输出
- 盲评模式隐藏并打乱模型身份，投票后揭示
- 对战指标含 TTFT、生成速度、token 与估算成本
- key 存 localStorage，不经过服务器

## 适用场景

- 用自己的 API key 并排对比几个模型的回答质量
- 对比不同模型生成网页/游戏/3D 场景的代码效果
- 查看某模型的速度与成本指标后再选型

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L14: - **Playground** — the original bring-your-own-keys arena at `/playground`:
> L18: - **Side-by-side battles** — run one prompt against up to 6 models at once and watch every answer stream in.
> L24: - **Bring your own keys** — Direct provider keys stay in `localStorage`. OpenCode uses a local pairing code. API ke

## 星数曲线

```mermaid
xychart-beta
    title "midudev/isbetter.ai 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 61 --> 66
    line [62, 63, 64, 65, 65]
```

2026-11-25 62 → 2026-12-24 65（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `57e5dbb1aae1` · [字段定义](../../DATASET.md)*
