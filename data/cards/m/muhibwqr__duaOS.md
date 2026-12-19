# muhibwqr/duaOS

⭐ 26 · TypeScript · 推送 2026-10-07 · [GitHub](https://github.com/muhibwqr/duaOS) · [官网](https://duaos.com) · 个人维护

**为穆斯林用户提供语义搜索古兰经圣训并润色祈祷文的 Web 应用**

基于 Next.js 的语义搜索应用：将用户意图（问题、当前祈祷文或目标）通过向量搜索匹配到真主的尊名与圣训，再由 Mastra Dua agent（gpt-4o-mini）以先知风格流式润色祈祷文。文本嵌入用 text-embedding-3-small，语音输入经 /api/transcribe 调用 Whisper 转写。数据存于 Supabase（pgvector），API 路由带 Zod 校验、IP 限流与密钥服务端隔离。可部署到 Vercel。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pgvector 语义搜索匹配意图到 99 尊名、圣训与古兰经文
- Mastra agent 以先知风格流式润色祈祷文
- Whisper 语音转写，可选阿拉伯语模式
- IP 限流、Zod 校验与密钥服务端隔离等安全机制

## 适用场景

- 按遭遇的问题搜索相关经文与圣训
- 将口语化的祈祷文改写为先知风格
- 用语音输入代替打字进行搜索或祈祷

## 场景标签

`RAG` `语义搜索` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Match your intent (problem, current du'a, or goal) to Allah's Names and Hadith via semantic search, then refine your
> L89: - `src/app/api/refine/route.ts` – Mastra Dua agent stream (rate-limited, validated)

## 星数曲线

```mermaid
xychart-beta
    title "muhibwqr/duaOS 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-18 26 → 2026-12-19 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e3b7f31977a9` · [字段定义](../../DATASET.md)*
