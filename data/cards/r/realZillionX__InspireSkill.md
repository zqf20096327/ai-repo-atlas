# realZillionX/InspireSkill

⭐ 564 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/realZillionX/InspireSkill) · 组织维护 · 中文 README

**给科研者的启智平台本地 Agent 操控台：CLI+Skill+SDK**

将启智（OpenI）启智平台的算力调度与科研操作封装为本地套件，包含三个组件：inspire CLI（配额查询、Notebook、GPU 训练、Slurm 批处理、Ray 集群、在线推理、TensorBoard 读取、镜像/模型/数据集管理）、SKILL.md 技能手册（安装器自动部署到 13 种 Agent 客户端的 skills 目录）以及同步/异步 Python SDK。所有命令支持按名称寻址与 --json 输出；登录支持飞书扫码 CAS 与短信验证，支持多账号隔离。macOS/Linux/Windows 原生支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 安装器将 SKILL.md 自动部署至 Codex、Claude Code、Cursor 等 13 种 Agent 客户端
- 覆盖六类计算负载：GPU 训练、CPU Slurm、Ray 集群、在线推理、Notebook、TensorBoard
- Python SDK 提供同步 InspireClient 与异步 InspireAsyncClient，与 CLI 共享账号会话
- 按名称/别名寻址，无需底层内部 ID，全部命令支持 --json 结构化输出

## 适用场景

- 在 Claude Code 里用自然语言提交并盯守多机 GPU 训练任务
- 脚本化查询计算组空闲整节点与项目配额用量
- 从终端直读 TensorBoard 曲线的起止值与最新采样点
- 部署注册表模型或数据广场模型为在线推理服务

## 场景标签

`科研工具` `MLOps` · 领域:学习与行业

## 证据(README 行号)

> L19: **InspireSkill** 将启智平台的算力调度与日常科研操作搬进本地命令行，并配齐面向 AI Agent 的技能手册与类型化 Python SDK。你可以继续在熟悉的 Codex、Claude Code、Cursor 等本
> L132: ## 🔌 支持的 Agent 客户端

## 星数曲线

```mermaid
xychart-beta
    title "realZillionX/InspireSkill 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 558 --> 595
    line [577, 579, 582, 581, 584, 586, 587, 589, 590, 592, 568, 570, 561, 562, 564, 564]
```

2026-11-24 577 → 2026-12-23 564（-13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `de347e7dea2f` · [字段定义](../../DATASET.md)*
