# edgehero/pi-dispatch

⭐ 201 · JavaScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/edgehero/pi-dispatch) · 组织维护

**让开发者把 AI 编码代理批量后台运行与管理的调度器**

pi-dispatch 在用户自己的电脑或服务器上后台运行 pi 编码代理，把每类工作从陪同操作推进到定时/事件触发的后台执行：任务在一次性容器中运行，启动前检查花费上限，网页控制台集中展示所有任务状态。支持 GitHub/GitLab 项目上变更默认停在提案阶段由人决定。安装依赖 Node.js 22.19+ 与 Docker 或 Podman，通过 npm 分发，浏览器完成配置清单。Windows 上部分控制台步骤受限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个任务在一次性密封容器（Docker/Podman）中运行
- 启动任务前先检查花费上限，超限拒绝
- 三种参与程度：陪同监督、按需应答、完全后台并由第二个代理复核
- 自托管网页控制台统一查看任务与花费

## 适用场景

- 夜间定时或打标签触发自动修复 issue
- 让多个编码代理并行处理不同任务并由 AI 复核变更
- 查看各项目需要人工介入的比例再决定放权程度

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: work: **dark engineering**. It runs the pi coding agent for you in the background, on
> L19: a sealed box that is thrown away afterwards, stops at the spending limit you set, and shows up live on one web page
> L20: on GitHub or GitLab, the work stops by default at a proposed change, so what ships stays a person's decision.

## 星数曲线

```mermaid
xychart-beta
    title "edgehero/pi-dispatch 星数(近 13 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 186 --> 202
    line [188, 189, 187, 195, 196, 197, 196, 197, 198, 199, 200, 201, 201]
```

2026-10-29 188 → 2026-12-01 201（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `2b3d201c092e` · [字段定义](../../DATASET.md)*
