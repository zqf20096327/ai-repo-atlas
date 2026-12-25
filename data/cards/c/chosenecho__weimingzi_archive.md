# chosenecho/weimingzi_archive

⭐ 8 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/chosenecho/weimingzi_archive) · 个人维护 · 中文 README

**未明子公开视频文字稿与评论归档库，支持本地全文检索**

收录未明子（B站/YouTube）公开内容的归档仓库：1,690 小时音频的 qwen3-asr 转录（.txt/.srt/词级 .json）、1,797 个视频的润色 Markdown 文字稿（约 2,411 万字）、动态/专栏/评论与图片归档，以及 SQLite FTS5 本地全文检索数据库。仓库本体只含目录清单与 Python 下载脚本，实际文件托管于 GitHub Releases 按需下载；仅支持 Python 3.9+ 标准库，无第三方依赖。MIT 协议仅覆盖脚本与文档，收录内容二创不获任何授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三类内容模块：asr 转录、polished 精校 Markdown、archive 多平台归档
- SQLite FTS5 本地全文检索，最少 3 字关键词搜索出处
- 四种下载 preset（light/media/raw/full）加 db-only 选项
- Python 3.9+ 标准库运行，无需第三方库

## 适用场景

- 检索某句话出自未明子哪个视频或哪一期
- 下载文字稿做阅读或文本二次分析
- 对评论与动态数据做本地备份与查询

## 场景标签

 · 领域:内容归档/知识库

## 证据(README 行号)

> L3: 这里收集并整理了 **未明子**（`weimingzi` / `wujixuanshi`，B 站 `UID 23191782` · YouTube `@wujixuanshi`）公开发布过的视频文字稿、字幕、动态、专栏和精选评论，方
> L18: - **整理好的阅读版文字稿（`polished`）**：把视频语音自动断句、纠错并排版成了带 `# 标题` 的 Markdown 文章（共 1,797 个视频、2,088 个分P，约 2,411 万字），最适合直接阅读。
> L19: - **原始语音转文字与字幕（`asr`）**：基于 `qwen3-asr` 转出来的纯文本 `.txt` 和带时间轴的 `.srt` 字幕（总计约 1,690 小时音频，另附逐字时间轴 `.json`）。

## 星数曲线

```mermaid
xychart-beta
    title "chosenecho/weimingzi_archive 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-18", "2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 9
    line [3, 6, 7, 8, 8]
```

2026-12-12 3 → 2026-12-25 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `7e019ea184e5` · [字段定义](../../DATASET.md)*
