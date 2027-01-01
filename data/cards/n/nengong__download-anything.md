# nengong/download-anything

⭐ 287 · Python · 推送 2026-12-31 · [GitHub](https://github.com/nengong/download-anything) · [官网](https://github.com/nengong/download-anything#readme) · 个人维护 · 中文 README

**给个人与 AI Agent 的全能下载与结构化归档 CLI/Skill**

提供 CLI 与 Agent Skill 双入口的下载工具：输入链接、分享口令、DOI、ISBN 或包名，下载视频、图片、播客、文章、论文、电子书、网盘文件与安装包，并自动落盘字幕、封面、音轨、BibTeX 与 Markdown 等配套附件。内置口令剥离、基于 ffprobe/pypdf 等的完整性校验、500MB 单文件上限、SQLite 缓存索引与 Obsidian 同步。凭据可通过浏览器提取或环境变量注入，支持无头/Docker/CI 运行。Python 3.10+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 口令与脏链接剥离：识别 URL、网盘提取码、DOI、ISBN 与 MD5
- 主文件与配套附件同步落盘（.srt/.bib/.info.json/.md 等）
- 基于 ffprobe/pypdf/Pillow/zipfile 的文件完整性校验
- 支持 Obsidian Vault 同步与 SQLite 本地索引缓存

## 适用场景

- 把 B 站/抖音/小红书等分享口令直接交给命令行批量下载归档
- 让 Claude Code 等 Agent 安装 Skill 后代为下载并总结内容
- 下载 arXiv/DOI 论文并自动生成 BibTeX 引用
- 公众号与技术文章转 Markdown 并本地化配图同步到 Obsidian

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L17: > **All-in-one downloader CLI & AI Agent Skill** for videos, articles, podcasts, academic papers, books, cloud-driv
> L19: > **面向个人与 AI Agent 的全能下载与结构化归档工具**：提供 **命令行 CLI** 与 **Agent Skill** 双入口。从 App 分享口令或原始链接一键下载内容，自动落盘配套字幕、原画封面、独立音轨、Bi
> L41: 3. 将仓库的 `skills/download-anything` **整个文件夹**复制或链接到当前 Agent 的用户级技能目录：Codex 为 `~/.agents/skills/download-anything`，Cl

## 星数曲线

```mermaid
xychart-beta
    title "nengong/download-anything 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-18", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 275 --> 288
    line [276, 279, 281, 282, 283, 284, 285, 286, 287, 287]
```

2026-12-02 276 → 2027-01-01 287（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `032a4f132385` · [字段定义](../../DATASET.md)*
