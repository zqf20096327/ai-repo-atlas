# graphiq/thynote

⭐ 3 · Go · 推送 2026-12-24 · [GitHub](https://github.com/graphiq/thynote) · [官网](https://thynote.vercel.app) · 组织维护

**本地优先的桌面笔记应用，内置可提问笔记的 AI 助手**

基于 Go 与 Wails 构建的桌面笔记应用：富文本编辑、文件夹组织、`@` 链接关联笔记、按词义检索、任务复选框同步与课表分文件夹。内置助手可回答笔记相关问题、总结与解释选中段落，删除等敏感操作需经批准卡确认。笔记数据保存在本地，支持 Markdown 导出、局域网/USB 同步，无需账号。API key 存于系统钥匙串；提供 160+ 单元测试与助手决策 eval，CI 在 Groq 上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 助手可总结、解释与回答笔记内容，删除操作须经批准门
- 支持 Ollama 本地模型或自选云 provider 运行助手
- 本地优先：数据留在本机，Markdown 导出与局域网/USB 同步
- 内置 agent eval（5 次运行）与本地使用统计面板

## 适用场景

- 在本地管理课程或工作笔记并按课表自动归档
- 让助手总结或解释自己写的笔记段落
- 无账号、离线环境下保存与同步笔记

## 场景标签

`知识库管理` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: An *intelligent* simple notes app for your desktop.
> L9: The assistant can answer questions about your notes, summarise them, or explain a passage you've selected. It can ru
> L11: Your notes are saved on your computer. Back them up, export them as Markdown, or sync between computers over a loca

## 星数曲线

```mermaid
xychart-beta
    title "graphiq/thynote 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9157c38c7b90` · [字段定义](../../DATASET.md)*
