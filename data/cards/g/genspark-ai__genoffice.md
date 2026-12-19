# genspark-ai/genoffice

⭐ 15,429 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/genspark-ai/genoffice) · [官网](https://genoffice.ai/) · 组织维护 · 中文 README

**开源 AI 办公套件：本地编辑真实 Office 文档并内置 AI 代理**

GenOffice 是跨 macOS/Windows/Linux 的开源办公套件，包含文档、表格、幻灯片、PDF、HTML、Markdown 等七个应用，以原生 .docx/.xlsx/.pptx 格式打开与保存，仅重写被编辑的字节。内置 AI 代理以修订与 diff 形式提交改动，支持一键回滚和隐藏敏感选区；PDF 转换、Markdown 导出等在本地完成，仅 AI 调用离开本机。随附 genoffice CLI 与 agent skill，供编码代理在本机直接创建和编辑 Office 文件，API 密钥由用户自备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 打开并保存原生 .docx/.xlsx/.pptx，未编辑部分逐字节保留
- AI 编辑以修订/diff 呈现，支持快照回滚与选区对模型隐藏
- genoffice CLI 与 skill 供 Claude Code、Codex、Cursor 等代理调用
- 本地 SQLite 全文索引支持跨文件搜索与带出处提问

## 适用场景

- 在本地编辑和生成 Word/Excel/PowerPoint 文件
- 通过命令行或编码代理批量创建、转换 Office 文档
- 从一句话提示生成完整幻灯片并继续手工编辑
- 对本地文档库做全文搜索并带出处提问

## 场景标签

`AI 助手` `文档解析` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L29: GenOffice is a free, open-source alternative to Microsoft Office for macOS,
> L31: files, edits PDF, Markdown and HTML, and puts an AI agent next to every
> L64: - **Scriptable and agent-ready.** The app ships a `genoffice` command line and

## 星数曲线

```mermaid
xychart-beta
    title "genspark-ai/genoffice 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 12380 --> 15623
    line [12650, 12696, 12741, 12773, 12833, 12952, 12996, 13039, 13082, 13138, 13200, 13261, 13303, 13349, 13376, 13411, 13459, 13808, 14272, 14502, 14659, 14773, 14940, 15020, 15269, 15353]
```

2026-11-20 12,650 → 2026-12-19 15,353（+2,703）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `b765b8220dc7` · [字段定义](../../DATASET.md)*
