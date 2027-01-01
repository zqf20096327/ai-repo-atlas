# waynegakuo/nova-reel

⭐ 13 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/waynegakuo/nova-reel) · [官网](https://nova-reels.web.app/) · 个人维护

**面向影迷的 Angular 影视发现应用，AI 生成个性化推荐**

基于 Angular 20 SSR、Firebase 与 Google Genkit 的全栈影视发现应用，数据来源为 TMDB。核心功能包括目录浏览与搜索、收藏与可分享片单，以及四个 Genkit AI 流程：基于收藏的推荐、自然语言智能推荐、上传截图识别影视（Gemini 多模态视觉 + TMDB 验证）、基于真实评论的问答与限时问答游戏。AI 逻辑经 Cloud Functions v2 暴露，推荐结果在返回前逐条对照 TMDB 验证，前端用 Firestore 缓存并后台刷新。部署需 Firebase Blaze 计划、TMDB token 与 Gemini API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个 Genkit AI 流程：推荐、自然语言搜索、截图识片、评论问答
- Gemini 多模态视觉识别截图并经 TMDB 验证标题与置信度
- 推荐结果经 TMDB 校验并用 Firestore 缓存加后台刷新
- Angular 20 SSR 与预渲染，支持 Open Graph 元标签注入

## 适用场景

- 根据收藏获得个性化影视推荐
- 上传截图识别忘记片名的电影
- 用自然语言描述心情主题找片
- 在详情页向 AI 提问影片评价

## 场景标签

 · 领域:消费应用/影视娱乐

## 证据(README 行号)

> L10: Nova Reel is a full-stack Angular SSR movie and TV discovery application powered by **The Movie Database (TMDB)**, 
> L42: ### Genkit AI Experiences
> L83: ### 2. The 4 Genkit AI Flows

## 星数曲线

```mermaid
xychart-beta
    title "waynegakuo/nova-reel 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e27bb9a07fea` · [字段定义](../../DATASET.md)*
