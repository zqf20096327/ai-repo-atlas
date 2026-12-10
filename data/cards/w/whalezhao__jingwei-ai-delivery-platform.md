# whalezhao/jingwei-ai-delivery-platform

⭐ 3 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/whalezhao/jingwei-ai-delivery-platform) · 个人维护 · 中文 README

**AI 驱动的研发交付平台：需求到合入全流程服务化**

面向研发团队的服务化系统，串联「需求池 → 方案讨论 → Agent 开发 → AI 代码评审 → CI 自动放行 → 功能测试 → 通知」流程。技术栈为 Python 3.12+ FastAPI 后端、Node 20 + Playwright 测试执行节点、React 19 前端，集成 GitLab 13.12（webhook + 10 分钟轮询兜底）与 octo bot 播报。开发任务由 runner 节点驱动 claude CLI 在独立 worktree 中完成；LLM 配置按人员/研发组/项目三级解析，密钥用 Fernet 加密落库。当前为内部生产使用状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- runner 节点驱动 claude CLI 在独立 worktree 写代码并推送 MR
- MR 初审结论（可批准/需修改/未通过）回帖 GitLab 并群播报
- Playwright 按执行生成独立 run 目录，支持 AI 生成/修复 YAML 用例
- 自动放行 fail-closed：未配置白名单前缀绝不自动合入

## 适用场景

- 把 MR 初审、merge 轮询、CI 失败分析等散落脚本收敛成有状态机和审计留痕的系统
- 需求上传后由 AI 协写并派发为开发任务，自动走 MR 与 CI 流程
- 用 YAML 用例批量执行浏览器功能测试并产出报告与截图

## 场景标签

`代码审查` `浏览器自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L14: > 「人员 → 研发组 → 项目 → 需求 → 计划 → AI 开发任务 → MR → CI → 合入 → 功能测试 → 通知」全流程服务化系统。
> L23: - **Agent 开发**：方案一键派发为开发任务，runner 节点领任务，驱动 claude 在独立 worktree 里写代码、推送分支、建 MR；
> L47: |LLM|人员 → 研发组 → 项目三级配置解析（`vega/llm.py`），runner 侧 claude CLI|需求/方案/评审/CI 分析共用一套解析链|

## 星数曲线

```mermaid
xychart-beta
    title "whalezhao/jingwei-ai-delivery-platform 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `bab360929448` · [字段定义](../../DATASET.md)*
