# genspark-ai/genoffice

⭐ 15,697 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/genspark-ai/genoffice) · [官网](https://genoffice.ai/) · 组织维护 · 中文 README

**开源 AI Office 套件：本地编辑 docx/xlsx/pptx 并内置 AI 代理**

面向 macOS、Windows 与 Linux 的开源办公套件，含文档、表格、幻灯片、PDF、Markdown 与 HTML 七个应用。打开并保存原生 .docx/.xlsx/.pptx，AI 编辑以修订与 diff 呈现、支持一键回滚；文件转换在本机完成，仅 AI 调用出网。附 genoffice CLI 与 agent skill，供 Claude Code、Codex、Cursor 等编码代理在本地创建与编辑 Office 文件。支持自带密钥或登录 Genspark；语音控制为实验功能，默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 打开/保存原生 OOXML，未编辑部分逐字节保留
- AI 编辑落为修订与 diff，支持一键回滚与局部内容对模型隐藏
- PDF→Word/Excel/PowerPoint 在设备端转换
- 提供 genoffice CLI 与面向编码代理的 skill

## 适用场景

- 本地编辑 Word/Excel/PowerPoint 文件并用 AI 执行修改
- 用编码代理批量创建或转换真实 Office 文件
- 从提示词生成幻灯片并保持可编辑
- 在本机检索与问答多份文档并附来源

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L33: GenOffice is a free, open-source alternative to Microsoft Office for macOS,
> L35: files, edits PDF, Markdown and HTML, and puts an AI agent next to every
> L53: - **Local by design.** Files open, edit, save and convert on your machine.
> L72: - **Scriptable and agent-ready.** The app ships a `genoffice` command line and

## 星数曲线

```mermaid
xychart-beta
    title "genspark-ai/genoffice 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 12481 --> 15989
    line [12773, 12833, 12952, 12996, 13039, 13082, 13138, 13200, 13261, 13303, 13349, 13376, 13411, 13459, 13808, 14272, 14502, 14659, 14773, 14940, 15020, 15269, 15353, 15429, 15503, 15598, 15697]
```

2026-11-24 12,773 → 2026-12-23 15,697（+2,924）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `a4ba3ba15cfc` · [字段定义](../../DATASET.md)*
