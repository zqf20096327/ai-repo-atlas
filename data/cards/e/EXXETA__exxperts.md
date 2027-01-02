# EXXETA/exxperts

⭐ 548 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/EXXETA/exxperts) · [官网](https://exxperts.ai) · 组织维护

**给个人与团队的桌面 AI 工作区：按项目分房间管理任务与记忆**

基于 Electron 的开源桌面应用，为每个项目/客户提供独立"房间"，房间内 AI 基于该项目的文件工作，并以可读可改的 Markdown 笔记记录决策。支持起草邮件、生成报告/表格/幻灯片、填写网页表单、定时任务、读写 Slack/Google/Notion/Linear 等（经 MCP 连接器）。权限逐房间配置，命令在系统沙箱中运行；数据全部存本地，无云端账号。可用已有订阅登录或 API key，模型可切换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每项目一个房间，房间笔记为本地 Markdown 文件且可撤销文件改动（30 天）
- 跨房间提问与来源定位（点击答案中的数字可打开对应表格行）
- 命令经本地服务器按房间规则校验，保护开启时在系统沙箱运行
- 支持 ChatGPT/Claude 订阅登录、多家 API key、公司服务器及本地模型

## 适用场景

- 按客户/项目隔离管理 AI 协作与上下文记忆
- 让 AI 在后台做供应商比较、整理发票等定时任务
- 让 AI 操作文件夹与常用办公应用并保留撤销能力

## 场景标签

`AI 助手` `知识库管理` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Each room has an AI that works from one project’s files and remembers what you’ve decided.
> L120: Each room can use a different one. ChatGPT Plus or Pro and Claude Pro or Max connect with a sign-in, both still ex
> L80: - **Made with** TypeScript, Node.js, Fastify, React, Vite and Electron. Connectors speak MCP. The engine is our for

## 星数曲线

```mermaid
xychart-beta
    title "EXXETA/exxperts 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 458 --> 556
    line [466, 467, 468, 511, 516, 517, 518, 520, 521, 525, 539, 541, 543, 544, 545, 547, 548, 548]
```

2026-12-04 466 → 2027-01-02 548（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4340f6e022ac` · [字段定义](../../DATASET.md)*
