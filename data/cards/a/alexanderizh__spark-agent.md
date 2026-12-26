# alexanderizh/spark-agent

⭐ 111 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/alexanderizh/spark-agent) · [官网](https://www.yiqibyte.com/) · 个人维护 · 中文 README

**给开发者与重度知识工作者的本地优先桌面 Agent 工作台**

基于 Electron 的桌面 Agent 工作台，运行于 macOS/Windows/Linux。核心机制包括：可视化工作流（13 种节点类型、断点续跑）、Host Agent 调度成员 Agent 的团队协作、按任务强度分流三档模型并失败降级的自动路由、三层隔离的长期记忆（FTS5+向量混合检索）、知识库写入走人工审批。执行侧提供计划审批、四档工具权限控制、还原点回退与会话分叉。数据存本地 SQLite，凭据进系统凭据库。桌面安装包内置引擎，CLI 可选；源码构建需 Node.js 与 pnpm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 13 种节点的可视化工作流，快照落库支持断点续跑
- 自动路由按轮判定任务强度并分派三档模型，失败走规则兜底
- 长期记忆三层隔离，FTS5 与向量双路检索 RRF 融合
- 计划审批、分级权限、还原点回退的可审查执行

## 适用场景

- 在一个桌面工作台里编排多 Agent 分工完成开发任务
- 配置多模型渠道并按任务强度自动分流
- 把团队 API 和脚本封装为 Agent 可调用的工具
- 用画布组织图片视频生成与多媒体创作流程

## 场景标签

`多智能体` `工作流自动化` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L18: SparkWork 是面向专业开发者与重度知识工作者的桌面 Agent 工作台，运行于 macOS、Windows 和 Linux。它把任务编排、Agent 会话协作、模型智能路由、代码和文件工具、自定义应用，以及执行审查与回退放
> L120: - ☁️ **多 Provider 管理**：OpenAI 兼容 / Anthropic 协议、自定义渠道与多媒体模型渠道统一管理

## 星数曲线

```mermaid
xychart-beta
    title "alexanderizh/spark-agent 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-26"]
    y-axis "stars" 110 --> 123
    line [121, 122, 113, 111, 111]
```

2026-11-27 121 → 2026-12-26 111（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9a38107cd55e` · [字段定义](../../DATASET.md)*
