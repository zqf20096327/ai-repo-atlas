# Tencent/LoopForge

⭐ 6,405 · Go · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/Tencent/LoopForge) · [官网](https://loopforge.cn) · 组织维护 · 中文 README

**自托管工作台：编排编码代理交付代码并经人工审批**

自托管平台，团队通过聊天与编码代理协作交付软件：Main Bot 在 Docker 沙箱中打开仓库、按项目角色委派任务并提交 PR；可验证的工作方式可保存为 LOOP（含代理节点、脚本节点、人工审批门的可复用交付流程），支持条件路由与分支汇合。以 Go 服务实现，通过 start.sh 拉取 GHCR 镜像并启动 MySQL 与平台服务，监听 0.0.0.0:8090，面向可信团队部署（Docker socket 直通宿主 daemon）。Local 模式已标记弃用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LOOP 工作流包含 Agent、Script、Human-gate 与子 LOOP 节点
- 十个编码代理 CLI 作为执行器，每个角色可选 CLI 与模型
- 人工审批门可暂停、退回指定步骤或从任意节点重跑
- 支持 GitHub 设备码授权连接仓库，无需 PAT

## 适用场景

- 团队用编码代理按固定阶段交付需求并保留人工审批
- 把已验证的修复流程固化为可复用的 LOOP
- 自托管环境下集中管理多个编码代理 CLI 的密钥与运行

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L24: **LoopForge** is a self-hosted workspace where your team ships software with coding agents. Describe what you need 
> L26: Coding-agent CLIs do the work: CodeBuddy, Codex, Claude Code, OpenCode, Cursor CLI, Antigravity, Kimi Code, Pi, Dee

## 星数曲线

```mermaid
xychart-beta
    title "Tencent/LoopForge 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 7030
    line [154, 217, 310, 527, 666, 812, 1368, 2317, 3065, 3786, 4046, 5259, 5495, 5644, 5874, 6091, 5993, 6084, 6135, 6175, 6349, 6106, 6249, 6332, 6377, 6405, 6405]
```

2026-11-08 154 → 2026-12-08 6,405（+6,251）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `05377df61aee` · [字段定义](../../DATASET.md)*
