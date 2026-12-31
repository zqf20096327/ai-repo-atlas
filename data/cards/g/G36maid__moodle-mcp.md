# G36maid/moodle-mcp

⭐ 35 · Rust · MIT · 推送 2026-12-01 · [GitHub](https://github.com/G36maid/moodle-mcp) · [官网](https://moodle.ntnu.cc) · 个人维护 · 中文 README

**让 AI agent 操作 Moodle 课程/作业/论坛/成绩的 MCP server**

用 Rust 基于 rmcp SDK 构建的 MCP server，以单个静态二进制形式提供，使 LLM agent 能以用户身份登录 Moodle 并执行读取课程、获取作业 PDF 并转为 markdown、上传文件、提交草稿等操作，共 22 个工具（20 个专用工具加 opt-in 的 WS 函数逃生舱）。同一二进制也可作为 CLI 使用，支持管道与 cron。写操作默认需用户确认，提交保持草稿状态；已对 Moodle 3.7、4.5、5.2 实测验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个类型化工具覆盖学生全流程，含 opt-in 的 ~350 个 WS 函数逃生舱
- 单静态二进制，无运行时依赖，内含文档转换与 auth CLI
- 工具以本地文件路径收发而非 base64，结果内嵌下一步调用的 ID
- 写操作先确认、提交保持草稿，不提供答题功能

## 适用场景

- 让 agent 汇总本周作业截止日期并生成学习计划
- agent 读取作业附件 PDF 后代写并提交草稿
- 用 CLI 管道脚本拉取课表与论坛公告

## 场景标签

 · 领域:教育/LMS 基础设施

## 证据(README 行号)

> L21: A Model Context Protocol server that lets
> L27: Built in Rust on the official MCP SDK (`rmcp`).
> L36: moodle-mcp signs the agent in as you. 20 typed tools cover the full student

## 星数曲线

```mermaid
xychart-beta
    title "G36maid/moodle-mcp 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-07", "2026-12-24", "2026-12-26", "2026-12-31"]
    y-axis "stars" 29 --> 36
    line [30, 31, 32, 34, 35, 35]
```

2026-12-02 30 → 2026-12-31 35（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `7d40502836f2` · [字段定义](../../DATASET.md)*
