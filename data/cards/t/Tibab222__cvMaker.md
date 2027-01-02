# Tibab222/cvMaker

⭐ 31 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Tibab222/cvMaker) · [官网](https://github.com/Tibab222/cvMaker/releases/latest) · 个人维护

**本地优先求职应用：按职位定制简历并追踪申请**

本地运行的 Electron 求职管理工具：从主档案为每个职位生成定制简历并导出 PDF，离线运行语义匹配打分（MiniLM 嵌入 + 余弦相似度 + 关键词匹配），提供 Kanban 申请流水线、每日职位抓取（Adzuna/Greenhouse/Lever/Ashby）、浏览器扩展保存职位并自动填表、面试准备与求职信生成。AI 可选：无需 AI 也能离线匹配；可接本地 Ollama 或自带 API key 的云端模型；通过 MCP 与 Claude Desktop/Code 连接，Claude 可读取档案并起草简历，用户可按区域控制 Claude 读写权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一份主档案生成每个职位的定制简历并导出 PDF
- 离线语义匹配：MiniLM 嵌入向量存 SQLite + 余弦相似度打分
- 通过 MCP 连接 Claude Desktop/Code，按区域控制 AI 读写权限
- 浏览器扩展一键保存 LinkedIn/Indeed/Workday 职位并自动填表

## 适用场景

- 针对每个职位快速产出定制简历
- 用看板追踪申请进度并统计回复/面试率
- 每日自动发现新职位并按个人档案排序
- 让 Claude 起草简历或准备面试问题

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L16: - **100% local.** Your profile, applications and offers stay on your computer. Matching runs offline.
> L66: - **No AI needed**: matching and scoring run offline.
> L67: - **Local**: Ollama, detected and set up by the app.
> L90: electron/     main process: services, IPC, local server, MCP tools

## 星数曲线

```mermaid
xychart-beta
    title "Tibab222/cvMaker 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 20 --> 32
    line [22, 21, 22, 29, 30, 31, 31]
```

2026-12-03 22 → 2027-01-02 31（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `325e00b42531` · [字段定义](../../DATASET.md)*
