# LinhNet1992/runpod-cli

⭐ 680 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/LinhNet1992/runpod-cli) · [官网](https://linhnet1992.github.io/runpod-cli/) · 个人维护

**面向 ML 工程师的 Runpod GPU 云命令行管理工具**

Runpod 平台的 Windows 10/11 命令行工具，覆盖 pod 管理（list/create/stop/delete/get/ssh）、按 templateId 部署模板、network volume 操作（查看挂载、移动与拉取 checkpoint）。README 以平台工程师访谈形式展示日常工作流：终端循环替代 web 控制台操作，适用于为客户训练任务启停 GPU pod 并在任务间管理卷。标注为独立撰写页面，与 Runpod 官方无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- runpodctl 提供 pod 生命周期管理命令（list/create/stop/delete/get/ssh）
- 通过 templateId 一键部署模板并复用
- volume 操作支持 checkpoint 存取与任务间数据迁移
- 提供 Windows 10/11 下载安装与在线参考文档

## 适用场景

- 在终端里启停和管理客户的 GPU 训练 pod
- 用模板 ID 快速重复部署相同镜像的训练环境
- 在任务间通过 network volume 保存和搬运 checkpoint
- 任务结束前清理 pod 避免持续计费

## 场景标签

 · 领域:云计算/MLOps 基础设施

## 证据(README 行号)

> L5:  Runpod Cli, GPU cloud CLI, pod management, template deployment, volume operations
> L26: Most mornings start with `runpodctl pod list` to see what survived overnight, then `runpodctl pod create` for whate
> L60: Runpod Cli is a tool from Runpod. This page is an independent write-up and is not affiliated with or endorsed by Ru

## 星数曲线

```mermaid
xychart-beta
    title "LinhNet1992/runpod-cli 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 646
    line [56, 183, 260, 377, 433, 505, 577, 593, 593]
```

2026-12-24 56 → 2027-01-02 593（+537）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4eea8f7f0cea` · [字段定义](../../DATASET.md)*
