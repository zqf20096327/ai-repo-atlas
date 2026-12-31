# Qovery/qovery-skills

⭐ 16 · Shell · 推送 2026-12-04 · [GitHub](https://github.com/Qovery/qovery-skills) · 组织维护

**Qovery K8s 部署 AI agent 技能包（13 个，兼容 SKILL.md）**

Qovery 官方发布的 Agent Skills 集合，共 13 个技能，覆盖应用部署、故障诊断、成本优化、部署提速、PR 预览环境、Terraform 清单生成、API 策略令牌创建、组织只读评估等运维场景。技能遵循 Agent Skills 开放标准，通过安装脚本放置到 .claude/skills/ 或 .agents/skills/ 目录被工具发现；支持组织级预设（Console 中按角色/个人分配技能内容），预设内容被视为数据并有安全约束。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个技能覆盖部署、诊断、成本优化、提速、预览环境、Terraform 导出等
- 遵循 Agent Skills 开放标准，兼容 30+ 支持该标准的 AI 编码工具
- 组织预设机制：管理员按组织/角色/个人分配技能与团队指令
- 一条 curl 安装脚本全局或按项目安装全部技能

## 适用场景

- 通过 AI agent 将应用部署到 Kubernetes 并自动修复部署失败
- 对 Qovery 组织做只读最佳实践评估并生成差距分析报告
- 从现有 Qovery 配置生成 Terraform 清单并导入状态
- 为每个 PR 创建带自动关停的预览环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: AI agent skills for deploying and troubleshooting applications on Kubernetes using Qovery. Compatible with **30+ AI 

## 星数曲线

```mermaid
xychart-beta
    title "Qovery/qovery-skills 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-12", "2026-12-31"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-01 14 → 2026-12-31 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `7e1b3b5cac99` · [字段定义](../../DATASET.md)*
