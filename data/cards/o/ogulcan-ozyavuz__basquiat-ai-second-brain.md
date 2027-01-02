# ogulcan-ozyavuz/basquiat-ai-second-brain

⭐ 3 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ogulcan-ozyavuz/basquiat-ai-second-brain) · 个人维护

**面向碎片思考者的本地优先 AI 笔记与团队任务应用**

基于 Tauri 2 / React 19 / SQLite 的 macOS/Windows/Linux 桌面笔记应用：任意应用上通过全局快捷键快速捕获笔记与任务，由 Claude 自动生成标题、分类、摘要与行动项，构建知识图谱，支持带编号引用的笔记问答、个人与团队看板（@mention 路由）。本地优先，笔记存于 SQLite，不带自有服务器，需用户自带 Anthropic API key。安装包尚未签名；除 AI 功能外可无 key 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全局快捷键在任意应用上快速捕获，草稿 Esc 后保留
- AI 自动生成标题/分类/摘要/行动项，手动设置内容保持锁定
- 笔记问答带编号引用，范围可限定为全部/项目/个人
- 本地 SQLite + FTS5，私有笔记不发送给模型

## 适用场景

- 会议/通勤中随手记碎片想法，由 AI 自动归档整理
- 团队按 @mention 将笔记中的事项路由到成员看板
- 围绕项目或人物检索并追问历史决策

## 场景标签

`知识库管理` `知识图谱` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: ### An AI-native second brain for people who think in fragments.
> L43: |**AI that files for you**|Every note gets a title, a category, a project, people, topics, a summary, key points an
> L57: - **Local-first.** Notes live in SQLite on your computer. There is no Basquiat server.

## 星数曲线

```mermaid
xychart-beta
    title "ogulcan-ozyavuz/basquiat-ai-second-brain 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `a15cdbe67231` · [字段定义](../../DATASET.md)*
