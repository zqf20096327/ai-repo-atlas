# sherawatkamal/Newcomer

⭐ 13 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/sherawatkamal/Newcomer) · [官网](https://sherawatkamal.github.io/Newcomer/) · 个人维护

**面向开发者的本地 AI 调试 CLI：定位命令失败原因并验证修复**

Newcomer 是一个 Python CLI 与本地仪表盘，用于查明命令失败的原因并检验修复补丁是否有效。工作流分四阶段：在干净的 Docker 容器中两次复现失败、用受控实验测试多个竞争假设、生成补丁、再在全新容器中独立验证（无模型参与）。本地模型仅负责提出假设与补丁，执行与判定由普通代码完成；测试、CI 等受保护文件的改动会被拒绝。复现与验证无需模型；AI 诊断与修复为实验性功能。需要 macOS/Linux、Python 3.11+、Git 与 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模型只提议假设与补丁，实验结果与修复验证由代码独立判定
- 复现、实验与验证均在干净 Docker 容器中运行，结果可复现
- 受保护文件机制：补丁改动测试/CI 文件即被拒绝
- 无需模型即可测试自己的假设（plan.json）与验证自己的修复（repairs.json）

## 适用场景

- 命令在本地失败时，用受控实验找出真正原因
- 模型给出的补丁在干净容器中独立验证后再人工应用
- 让 agent 按项目 README 走一遍，报告新手会在哪里卡住
- CI 中以退出码区分 verified/rejected/inconclusive 等判定结果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: Newcomer finds out why a command fails, and tests whether a repair really works. It reproduces the failure in clean
> L104: You choose how far to go. Reproducing needs no model, and you can supply your own explanations and patches for the

## 星数曲线

```mermaid
xychart-beta
    title "sherawatkamal/Newcomer 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-27 12 → 2026-12-30 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `580ba9c0bb52` · [字段定义](../../DATASET.md)*
