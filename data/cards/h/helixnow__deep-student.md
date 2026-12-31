# helixnow/deep-student

⭐ 543 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/helixnow/deep-student) · [官网](https://www.deepstudent.cn) · 组织维护 · 中文 README

**本地优先的 AI 学习工作台，面向学生的 13 个内置学习应用**

基于 Electron 的开源本地优先学习工作台，由自主 study agent 直接操作 13 个内置应用（笔记、思维导图、浏览器、题库、闪卡、作文批改、翻译等）。支持 PDF/Word/EPUB 深度阅读、讲座音视频转录、arXiv/OpenAlex 检索、FSRS-6 间隔重复与 .apkg 双向导入。默认本地存储无需账号，数据留存设备端，支持 WebDAV/S3 加密同步。桌面端提供安装包，WebUI 可自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- study agent 直接向各内置应用写入结构化输出，含 Ask/Plan/Craft 权限模式与逐回合 diff 回滚
- 15 个预设模型服务商，含无密钥本地 Ollama 模型与官方 DeepSeek API
- FSRS-6 间隔重复、.apkg 导入导出与 AnkiConnect 同步，无需外部 Anki
- 本地存储默认、无账号要求，AGPL-3.0-or-later 许可

## 适用场景

- 在一个本地工作台内完成文献阅读、笔记与闪卡制作
- 导入试卷照片生成练习集并由 AI 批改
- 转录本地讲座录音并按时间戳提问
- 按考试日期生成每日复习队列

## 场景标签

`知识库管理` `RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L9: An open-source, local-first AI learning workbench.
> L10: Integrates 13 native study apps operated directly by an autonomous study agent.
> L74: - **Flexible model & search providers**: Ships with 15 preset model providers (automatic API key detection and slot

## 星数曲线

```mermaid
xychart-beta
    title "helixnow/deep-student 星数(近 23 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 468 --> 549
    line [474, 481, 488, 486, 489, 493, 496, 498, 497, 500, 502, 508, 511, 512, 513, 516, 518, 519, 527, 534, 535, 540, 543]
```

2026-12-02 474 → 2026-12-31 543（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c97deb276186` · [字段定义](../../DATASET.md)*
