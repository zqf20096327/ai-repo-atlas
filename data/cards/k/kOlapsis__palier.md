# kOlapsis/palier

⭐ 33 · Go · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/kOlapsis/palier) · [官网](https://kolapsis.github.io/palier/) · 个人维护

**AI 规划升级路径的 Docker Compose 自动更新工具**

用 Go 编写的单二进制/容器工具，自动更新机器上的 Docker Compose 技术栈：读取每个被跳过版本的发布说明，由 AI 从封闭操作列表中规划升级路径，代码层校验计划（禁止跳步、引用必须逐字来自说明），随后逐步应用，每步前做包含 Compose 文件、.env、镜像与卷副本的恢复点，失败即回滚到上一验证步。支持数据库大版本导出再导入升级、版本成熟期延迟、安全公告优先、S3/SFTP/WebDAV 备份、多种通知渠道与 Web 界面。面向自托管/homelab 运维者。实践中需要 AI key，无 key 时仅按版本号工作。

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

- 读取全部被跳过版本的发布说明并提取带引文的事实，AI 从封闭操作列表生成计划
- 每步前做全栈恢复点，失败回滚到最后一个验证过的步骤
- PostgreSQL/MySQL/MariaDB 大版本通过导出再导入升级，旧卷不动并比对数据完整性
- 备份可发送到 S3/SFTP/WebDAV/rclone 远端，备份失败则不应用任何更新

## 适用场景

- 让 GitLab 这类有强制升级路径的自托管应用安全跨越多个大版本
- 自动跟进 Immich、n8n 等快速迭代的应用并处理 Compose 结构变更
- 按 minor/patch/all/off 粒度控制自动应用策略
- 更新前把数据库和卷备份到外部存储

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: Palier updates the Docker Compose stacks of a machine on its own. It does more than bump a tag: it reads the release
> L54: 4. **Plan.** From those facts, the AI picks operations from a closed list: `set_image`, `compose_edit`, `recreate`,
> L111: |`PALIER_AI_PROVIDER`, `PALIER_AI_URL`|`anthropic`, empty|`openai` for an OpenAI-compatible API, including a model

## 星数曲线

```mermaid
xychart-beta
    title "kOlapsis/palier 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-22", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 17 --> 34
    line [18, 21, 22, 25, 26, 27, 29, 32, 33, 33]
```

2026-12-03 18 → 2027-01-01 33（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5d4bfe893108` · [字段定义](../../DATASET.md)*
