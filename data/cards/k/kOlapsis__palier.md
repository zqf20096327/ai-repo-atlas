# kOlapsis/palier

⭐ 33 · Go · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/kOlapsis/palier) · [官网](https://kolapsis.github.io/palier/) · 个人维护

**为 Docker Compose 自托管栈自动升级，AI 读取发布说明并分步执行**

以单个 Go 二进制/容器运行的 Docker Compose 栈自动更新工具：扫描 Docker 引擎容器并分组为栈，从 OCI 注册表读取新版本，逐条读取所有跳过版本的 release notes 与安全公告，由 AI 生成受限于封闭操作清单的升级计划，代码层校验后分步应用，每步前建立全栈还原点，失败时回滚到最后一个验证通过的步骤。支持数据库主版本导出重导入升级、统一版本镜像组联动、S3/SFTP/WebDAV 备份导出与邮件/webhook/ntfy 等通知。提供自动/次版本/补丁/手动四级自动模式与可选 Web 界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 读取全部中间版本 release notes 并生成引用可溯源的升级计划，代码层验证计划
- 每步前对 Compose 文件、.env、镜像与卷建立还原点，失败回滚到上一验证步骤
- PostgreSQL/MySQL/MariaDB 主版本通过导出重导入升级，新旧卷数据比对
- 数据库备份可发送至 S3/SFTP/WebDAV 或任意 rclone 远端，备份失败不应用更新

## 适用场景

- homelab 自托管栈长期无人值守自动升级
- GitLab 等有强制升级路径的应用跨多个大版本迭代升级
- Immich 等附带 Compose 破坏性变更的应用升级
- 数据库镜像跨主版本升级且保留旧卷数据

## 场景标签

 · 领域:DevOps/容器运维

## 证据(README 行号)

> L54: 4. **Plan.** From those facts, the AI picks operations from a closed list: `set_image`, `compose_edit`, `recreate`,
> L104: - **An AI key** is needed in practice. Without it, Palier works on version numbers only, without reading what chan
> L111: |`PALIER_AI_PROVIDER`, `PALIER_AI_URL`|`anthropic`, empty|`openai` for an OpenAI-compatible API, including a model

## 星数曲线

```mermaid
xychart-beta
    title "kOlapsis/palier 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-22", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 17 --> 34
    line [18, 21, 22, 25, 26, 27, 29, 32, 33, 33]
```

2026-12-04 18 → 2027-01-02 33（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `43880984e118` · [字段定义](../../DATASET.md)*
