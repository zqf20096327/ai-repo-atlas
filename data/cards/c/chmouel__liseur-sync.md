# chmouel/liseur-sync

⭐ 39 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/chmouel/liseur-sync) · [官网](https://chmouel.github.io/liseur-sync/) · 个人维护

**自托管电子书与有声书阅读进度同步和统计服务器**

用 Go 编写的自托管服务器，记录电子书与有声书的阅读/收听进度并跨设备同步。支持 EPUB 书库管理（按作者、系列浏览、全文搜索）、多用户权限与独立书签，内置浏览器阅读器，兼容 Liseur、KOReader、OPDS 应用等客户端。提供阅读时长统计、生词本、M4B 有声书播放与 Audiobookshelf 双向同步；可选调用 OpenAI 或兼容服务商做翻译、文本转有声书，并可接入 ChatGPT/Claude 助手查询书库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨设备同步阅读位置、笔记、高亮与阅读时长（支持 KOReader/KoInsight、OPDS）
- 有声书与电子书进度互通，支持 Audiobookshelf 双向同步与 Spotify 续听
- 可调用 OpenAI 或兼容服务商生成翻译版 EPUB 与多角色配音有声书
- 生词本记录与跨设备复习，CSV 导出书单与进度

## 适用场景

- 在家用电子阅读器读一半，通勤时在手机上接着读
- 家庭多成员共享书库但各自保留书签和阅读历史
- 把已有电子书转成有声书并配多角色语音
- 让 AI 助手回顾某本书读到当前章节前的人物情节

## 场景标签

 · 领域:阅读/媒体服务器

## 证据(README 行号)

> L18: LiseurSync runs on your own computer. It works with the books you
> L78: LiseurSync can translate a book
> L95: You can connect ChatGPT, Claude or another assistant

## 星数曲线

```mermaid
xychart-beta
    title "chmouel/liseur-sync 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 28 --> 40
    line [29, 30, 31, 32, 33, 35, 36, 37, 38, 39, 39]
```

2026-12-04 29 → 2027-01-02 39（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `4c3650a1b892` · [字段定义](../../DATASET.md)*
