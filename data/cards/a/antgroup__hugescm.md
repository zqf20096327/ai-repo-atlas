# antgroup/hugescm

⭐ 134 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/antgroup/hugescm) · 组织维护 · 中文 README

**面向 AI 模型与大型仓库的云原生版本控制系统**

代号 zeta 的云原生版本控制系统，将元数据存于分布式数据库、文件内容存于对象存储，针对大规模仓库设计，声明适用于 AI 模型开发、游戏开发与 monorepo 场景。命令集与 Git 类似（checkout/add/commit/push/pull/switch/stash），支持稀疏检出、按需下载、单文件检出、CDC 分块处理大文件、三种 pull 策略，并提供 zeta-mc 从 Git 迁移仓库与 hot 维护工具。构建依赖 Golang 与 bali 打包工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 元数据与文件数据分离：数据库 + 对象存储架构
- Fragment 对象与 CDC 内容定义分块处理大文件（如数十至数百 GB 的 checkpoint）
- 按需检出、稀疏检出、单文件检出，非全量 clone
- 提供 zeta-mc Git 迁移与 hot 仓库维护工具

## 适用场景

- AI 训练 checkpoint 与大模型的版本管理和增量更新
- 游戏美术资源等大二进制文件的版本控制
- 大规模数据集版本管理与标注协作
- 把现有 Git 仓库迁移到 HugeSCM

## 场景标签

 · 领域:开发工具/版本控制

## 证据(README 行号)

> L13: HugeSCM (codename zeta) is a cloud-native version control system designed for large-scale repositories. By separati
> L26: - Store checkpoint files (tens to hundreds of GB)

## 星数曲线

```mermaid
xychart-beta
    title "antgroup/hugescm 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-24", "2026-12-25"]
    y-axis "stars" 131 --> 135
    line [132, 133, 134, 134]
```

2026-11-26 132 → 2026-12-25 134（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `23c0fab3636b` · [字段定义](../../DATASET.md)*
