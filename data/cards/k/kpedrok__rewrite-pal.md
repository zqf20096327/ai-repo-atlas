# kpedrok/rewrite-pal

⭐ 68 · TypeScript · MIT · 推送 2026-11-20 · [GitHub](https://github.com/kpedrok/rewrite-pal) · [官网](https://www.rewritepal.com) · 个人维护

**面向写作者的 AI 文本重写 Web 应用，润色文风与语言**

MIT 许可的开源 Web 重写工具：接收用户提交的文本，在保留原意的前提下按可选的语气、角色和输出语言生成重写结果。技术栈为 Next.js 16 + React 19 + TypeScript，通过 Vercel AI SDK 调用 OpenAI 生成内容；使用 Upstash Redis 实现速率限制和公开的重写计数器，提交文本发往 OpenAI 处理且不写入应用数据库或日志。需配置 OpenAI API key 与 Redis 凭据才能启用实时重写，本地开发基于 Bun 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按可选语气、角色和语言重写文本
- 基于 Vercel AI SDK 调用 OpenAI 生成
- Upstash Redis 速率限制与公开重写计数器
- 提交文本不写入数据库或日志

## 适用场景

- 润色自己的英文写作并调整语气
- 将文本改写为其他语言输出
- 本地部署一个自托管的文本改写工具

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L6: RewritePal is a focused AI writing assistant that rewrites supplied text while
> L17: - Vercel AI SDK with OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "kpedrok/rewrite-pal 星数(近 4 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-06", "2026-11-30"]
    y-axis "stars" 67 --> 70
    line [68, 69, 68, 68]
```

2026-10-28 68 → 2026-11-30 68（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e0cc07e183e2` · [字段定义](../../DATASET.md)*
