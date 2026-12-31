# maplexrain/unyra

⭐ 198 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/maplexrain/unyra) · 个人维护 · 中文 README

**本地优先的 AI 探索式学习桌面应用：把问题变成可积累的学习材料**

基于 Electron 的本地优先学习应用：用户输入想理解的问题，由导师代理生成大纲并拆分为知识节点，四个角色代理（导师/助手/测验/设计）在同一目标下分工撰写教学文档、出题批改、制作互动课件。文档支持公式、图表与交互组件，数据以本地 YAML/JSON 文件存储；模型请求仅发送到用户配置的服务商，API key 留在本机。安装包目前面向 Windows 10/11 x64。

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

- 四角色代理团队：教学、调度、测验、课件制作，支持群聊与角色级独立配置
- 目标→大纲→节点→文档结构，节点依赖成图，概念可复用
- 本地优先：数据存为本地文件，仅模型/能力请求出站且仅允许预设与已配置地址
- 支持 MCP 服务器与 SKILL.md 技能的代理扩展，插件本地注册页面/命令/视频源

## 适用场景

- 把一个问题展开成长期学习大纲并逐节点生成教材与练习
- 离线阅读 PDF/网页并选词解释、批注、建新节点
- 组卷考试：本地判客观题、导师写错题解析并支持手写答题卡上传
- 通过局域网扫码把手机图片素材直接传入当前学习目标

## 场景标签

`多智能体` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L5:  **A local-first AI desktop app for exploratory learning**
> L7:  *Turn a question you want to understand into a goal, break it into knowledge nodes with an outline, and let a team 
> L119: - **Models**: DeepSeek is the default; built-in providers include DeepSeek, Kimi, Zhipu GLM, Alibaba Cloud Bailian

## 星数曲线

```mermaid
xychart-beta
    title "maplexrain/unyra 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 146 --> 202
    line [150, 156, 157, 158, 162, 163, 164, 167, 174, 177, 181, 184, 192, 198]
```

2026-12-02 150 → 2026-12-31 198（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `9a8986224ec1` · [字段定义](../../DATASET.md)*
