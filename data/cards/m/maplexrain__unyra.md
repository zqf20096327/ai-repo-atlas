# maplexrain/unyra

⭐ 181 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/maplexrain/unyra) · 个人维护 · 中文 README

**本地优先的探索式学习 AI 桌面应用，把问题变成可积累的学习资料**

Electron 桌面应用，将一个问题转化为目标、再展开为带依赖图的知识节点，由四个角色 agent（导师、助理、测验、设计）协作撰写教学文档、出题与制作课件。文档支持公式、图表、交互组件，附带可回放课堂、视频学习、PDF/网页精读与全屏考试。数据以本地 YAML/JSON 文件存储，模型请求只发往用户配置的 provider，主进程代理并限制请求地址。安装包面向 Windows 10/11 x64。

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

- 四角色 agent 团队：角色层对话、工作层后台执行任务并可关闭标签页继续运行
- 每个 agent 独立配置模型、提示词、MCP 服务器与 SKILL.md 技能，支持上下文压缩
- 本地文档工作区：Markdown/DOCX/EPUB 编辑阅读、导出 PDF、目标打包为 .unr 导入
- 考试循环：客观题本地判分、主观题由导师批改并生成错题讲解

## 适用场景

- 把想弄懂的问题展开成知识图谱并逐节点学习
- 长期系统学习一门领域，积累可复用的本地文档
- 给代码库或报错做一次性解读并生成练习
- 离线敏感环境下用本地模型服务做学习助手

## 场景标签

`知识图谱` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  **A local-first AI desktop app for exploratory learning**
> L7:  *Turn a question you want to understand into a goal, break it into knowledge nodes with an outline, and let a team 
> L119: - **Models**: DeepSeek is the default; built-in providers include DeepSeek, Kimi, Zhipu GLM, Alibaba Cloud Bailian

## 星数曲线

```mermaid
xychart-beta
    title "maplexrain/unyra 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 142 --> 184
    line [145, 147, 148, 150, 156, 157, 158, 162, 163, 164, 167, 174, 177, 181]
```

2026-11-27 145 → 2026-12-26 181（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `65b077b94e0d` · [字段定义](../../DATASET.md)*
