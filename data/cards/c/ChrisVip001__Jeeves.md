# ChrisVip001/Jeeves

⭐ 112 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ChrisVip001/Jeeves) · [官网](https://github.com/ChrisVip001/Jeeves/releases) · 个人维护 · 中文 README

**本地运行的 Rust agent 工作台：编码、提醒与核验**

基于 Rust 引擎构建的本地 agent 工作台，提供浏览器、终端 UI 与桌面三种使用方式，共享同一份本地历史。核心是单一内核：环境提供动作，模型可一次请求多个调用，由 host 决定可执行范围与留存证据。三种能力形态：Workbench 编码工作区（运行命令、展示 diff、执行测试）、Commitments 后续跟进提醒、Handoff 交接模拟器。通过连接配置接入模型服务商，支持 MCP 与 skills。0.2.0 为源码发布，需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个内核支撑三种检查形态：编码工作区、跟进提醒、交接模拟
- 同一本地历史可在终端、浏览器与桌面端继续使用
- 本地保存会话历史与跟进结果，重启后补执行 Check later 任务
- 提供已发布的评测报告，区分通过的测试与成功交付

## 适用场景

- 在本地工作区让 agent 修改代码并复核 diff 与测试结果
- 为文件检查设置延后提醒并稍后查看结果
- 通过脚本以 JSON 输出在命令行运行 agent 任务

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Jeeves is a local agent workbench built on a Rust engine.** Watch commands run, review the patch beside the conver
> L47: The kernel accepts a model and an environment. An environment offers zero or one action. A model can request severa

## 星数曲线

```mermaid
xychart-beta
    title "ChrisVip001/Jeeves 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-23"]
    y-axis "stars" 47 --> 119
    line [53, 59, 65, 102, 111, 112, 113, 112, 112]
```

2026-11-24 53 → 2026-12-23 112（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5e15a6ceaa48` · [字段定义](../../DATASET.md)*
