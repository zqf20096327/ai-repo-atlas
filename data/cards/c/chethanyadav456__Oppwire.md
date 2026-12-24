# chethanyadav456/Oppwire

⭐ 16 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/chethanyadav456/Oppwire) · [官网](https://oppwire.xyz) · 个人维护

**自托管桌面应用：把社交信息流筛选成机会与截止日期清单**

自托管桌面应用，通过 Chrome 扩展（Manifest V3）读取用户在 Instagram、LinkedIn、X、YouTube 上浏览的帖子，经本地 FastAPI+SQLite 后端分类为机会/事件/概念/新闻/噪音并给出 1-5 优先级。内置本地多语言嵌入分类器，支持 Tesseract 读取图片文字、faster-whisper 转录视频语音；托管 AI 提供商默认关闭，API key 存于系统钥匙串。提供 macOS/Windows/Linux 安装包，仅提示不代操作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Chrome 扩展离线队列采集四个平台的帖子，配对码绑定桌面端
- 本地嵌入分类器（约 120MB）可从用户纠正中学习类别
- 图片文字（Tesseract）与视频语音（faster-whisper，15 分钟内）本地处理
- 本地优先：仅监听 127.0.0.1，无服务器无账号

## 适用场景

- 把刷社交平台耗时的信息收集换成自动筛选的机会清单
- 按截止日期跟踪黑客松、活动与申请截止
- 个人账号数据留在本机、不依赖云服务的阅读过滤

## 场景标签

 · 领域:个人信息管理/内容过滤

## 证据(README 行号)

> L12: Oppwire is a self-hosted desktop app that reads your social feeds and turns them into a categorised, prioritised st
> L36: - Local backend (FastAPI + SQLite) that ingests posts and classifies them as opportunity, event, concept, news or n

## 星数曲线

```mermaid
xychart-beta
    title "chethanyadav456/Oppwire 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 8 --> 17
    line [9, 10, 11, 12, 16, 16]
```

2026-12-16 9 → 2026-12-24 16（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `140024852522` · [字段定义](../../DATASET.md)*
