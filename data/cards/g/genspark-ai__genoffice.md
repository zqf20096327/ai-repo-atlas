# genspark-ai/genoffice

⭐ 16,242 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/genspark-ai/genoffice) · [官网](https://genoffice.ai/) · 组织维护 · 中文 README

**开源 AI Office 套件：文档/表格/幻灯片/PDF 编辑器 + AI agent**

面向 macOS/Windows/Linux 的免费开源 Office 套件，打开并保存原生 .docx/.xlsx/.pptx，可编辑 PDF、Markdown、HTML，并导入 ODF 与旧版 .doc/.xls/.ppt/.hwp 格式（保存仅写 OOXML）。内置 AI 面板读取文件、执行修改，编辑以修订/快照形式呈现并可一键回滚，支持对模型隐藏选区。本地完成文件打开、编辑、转换；仅 AI 调用离开本机。附带 genoffice CLI 与 agent skill，供编码类 agent 本地创建/编辑 Office 文件。BYOK 或登录 Genspark 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 打开/保存原生 .docx/.xlsx/.pptx，仅重写被编辑部分、字节级保留其余内容
- AI 编辑以 tracked changes/快照呈现，支持一键回滚与选区隐藏
- 语音控制与幻灯片旁白视频导出（.mp4，含字幕与指针）
- genoffice CLI 与 agent skill 支持 Claude Code/Codex/Cursor 等本地操作 Office 文件

## 适用场景

- 在本地编辑 Word/Excel/PPT 文件并保留原有格式与字节内容
- 用自然语言或语音指令让 AI 修改打开的文档、表格、幻灯片
- 让 Claude Code/Cursor 等编码 agent 无界面地创建和编辑真实 Office 文件
- 把幻灯片生成带配音与字幕的演示视频发给客户或同事

## 场景标签

`AI 写作` `文档解析` · 领域:内容生成

## 证据(README 行号)

> L37: GenOffice is a free, open-source alternative to Microsoft Office for macOS,
> L39: files, edits PDF, Markdown and HTML, and puts an AI agent next to every
> L57: - **Local by design.** Files open, edit, save and convert on your machine.

## 星数曲线

```mermaid
xychart-beta
    title "genspark-ai/genoffice 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 12896 --> 16546
    line [13200, 13261, 13303, 13349, 13376, 13411, 13459, 13808, 14272, 14502, 14659, 14773, 14940, 15020, 15269, 15353, 15429, 15503, 15598, 15697, 15783, 15866, 15930, 15979, 16051, 16171, 16242]
```

2026-12-02 13,200 → 2026-12-31 16,242（+3,042）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `027d332e6b8f` · [字段定义](../../DATASET.md)*
