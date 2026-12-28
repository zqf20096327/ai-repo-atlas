# chmouel/liseur-sync

⭐ 38 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/chmouel/liseur-sync) · [官网](https://chmouel.github.io/liseur-sync/) · 个人维护

**自托管电子书/有声书进度同步与统计服务器**

用 Go 编写的自托管书库服务器：管理本地 EPUB 与 M4B/音频文件，按作者、系列组织并提供全文搜索；记录多设备阅读位置、笔记、高亮与阅读时长统计，支持多用户与权限隔离。可配合 Liseur、KOReader（KoInsight）、CrossPoint 及 OPDS 应用同步进度。可选 AI 功能：用 OpenAI 翻译书籍、生成有声书（按角色分配配音），以及连接 ChatGPT/Claude 助手查询书库；这些功能需 OpenAI 账户并产生费用。提供 Linux/macOS 安装脚本，基于 Docker 运行，MIT 许可。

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

- 多设备阅读位置、笔记与阅读时长同步，多用户独立书签
- 兼容 Liseur、KOReader、CrossPoint 及 OPDS 应用（Readest、Moon+ Reader 等）
- 可选 OpenAI 翻译书籍与生成有声书（角色分声）
- 与 Audiobookshelf 双向同步进度，支持 Spotify 听书后接续阅读

## 适用场景

- 在家用电子阅读器读书，通勤时在手机上接着读
- 管理本地电子书与有声书并统计每周阅读时长
- 把已有有声书与电子书对齐，边听边看高亮
- 学外语时保存生词与例句，跨设备复习

## 场景标签

 · 领域:阅读/自托管服务

## 证据(README 行号)

> L78: LiseurSync can use OpenAI to translate a book or make an audiobook.
> L93: You can connect ChatGPT, Claude or another assistant

## 星数曲线

```mermaid
xychart-beta
    title "chmouel/liseur-sync 星数(近 11 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 27 --> 39
    line [28, 29, 30, 31, 32, 33, 35, 36, 37, 38, 38]
```

2026-11-29 28 → 2026-12-28 38（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f64f47085b0b` · [字段定义](../../DATASET.md)*
