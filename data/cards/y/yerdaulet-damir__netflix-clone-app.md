# yerdaulet-damir/netflix-clone-app

⭐ 10 · TypeScript · NOASSERTION · 推送 2026-06-11 · [GitHub](https://github.com/yerdaulet-damir/netflix-clone-app) · [官网](https://x.com/aimyerdaulet) · 个人维护

**React Native 学习项目：Netflix 克隆应用，带 AI 电影推荐助手**

以 React Native + Expo 构建的 Netflix 界面克隆应用，单一 TypeScript 代码库可运行于 iOS、Android 与 Web。UI 功能包括动画主视觉、Top 10 与 Continue Watching 行、实时搜索与标题详情页；另含基于 OpenAI gpt-4o-mini 的 "For You" 推荐助手，通过将目录 JSON 注入系统提示并强制 JSON 模式，校验返回 id 后仅推荐应用自有目录中的条目。作为课程教学项目发布，面向无移动开发经验的新手；AI 功能需自备 OpenAI API key，其余界面无需配置即可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一代码库运行于 iOS、Android 与 Web（Expo Router + React Native Web）
- AI 推荐助手通过 JSON 模式与目录校验限定只能推荐真实目录条目
- 支持英文、俄文、哈萨克文等多语言回复
- AI 功能隔离在 services/openai.ts，便于改为后端代理

## 适用场景

- 作为 React Native 移动应用的入门学习项目阅读与修改
- 参考 grounded LLM 推荐的实现模式
- 在 iOS/Android/Web 上本地运行体验 Netflix 风格界面

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L28: **Netflix Clone is a free, open-source Netflix clone app built with React Native and Expo** that recreates the Netf
> L43: |🤖 **AI "For You" assistant**|Chat that recommends **only real catalog titles** via strict JSON — multilingual|

## 星数曲线

```mermaid
xychart-beta
    title "yerdaulet-damir/netflix-clone-app 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-19 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b89f8bd992b4` · [字段定义](../../DATASET.md)*
