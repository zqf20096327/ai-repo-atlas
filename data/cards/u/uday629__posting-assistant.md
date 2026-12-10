# uday629/posting-assistant

⭐ 5 · JavaScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/uday629/posting-assistant) · 个人维护

**桌面 AI 发帖助手：按个人风格写文案并经 Buffer 多渠道排期视频**

基于 Electron 的桌面应用，面向视频创作者、多账号社媒管理者与小型团队。用户在聊天中指定内容与渠道，应用按其历史帖与编辑习惯生成各平台文案（含 humanize 处理），并通过内嵌浏览器驱动 Buffer 网页完成上传、排期、队列检查与去重；还提供文件夹批量排期工作流、竞品主页研究与爆款帖分析。AI 默认使用本机 Ollama 模型，数据留在本地，无服务器与追踪；依赖 Buffer 免费账号，网页改版可能导致步骤失败。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Buffer 网页（非 API）一次上传分发到多渠道，每渠道独立文案
- 文案写作从用户历史帖与编辑中学习风格，含 humanize 处理
- 文件夹工作流：CSV 台账与 "next N" 批量排期
- 竞品研究：爆款帖标记、增长全程图表（限 YouTube/TikTok/Instagram）

## 适用场景

- 把同一视频一次性排期到 YouTube、Instagram、TikTok 等多平台
- 多账号社媒管理：每账号独立浏览器配置与登录
- 从视频文件夹按计划批量发布下一批内容
- 研究竞品主页的爆款帖与发布节奏

## 场景标签

`工作流自动化` `AI 写作` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L39:  An AI posting agent for your desktop. Pick videos and posts from your computer, let it write captions in your own 
> L50:  It is built with Electron. The AI parts run on a model that you choose, and by default that is a local model on yo
> L67:  Posting through Buffer Posts through the Buffer website in the app's own browser, not the API. One upload can go t

## 星数曲线

```mermaid
xychart-beta
    title "uday629/posting-assistant 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-11-30 3 → 2026-12-10 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `9544ffec4b3a` · [字段定义](../../DATASET.md)*
