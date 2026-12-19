# PerryLink/dsh-session-sync

⭐ 52 · JavaScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/PerryLink/dsh-session-sync) · [官网](https://www.npmjs.com/package/dsh-session-sync) · 组织维护 · 中文 README

**为 DeepSeek Harness 跨设备同步会话的 git 镜像插件**

面向 DeepSeek Harness 的主机端社区插件：把 $DSH_HOME/sessions 按不透明字节镜像进专用 git 工作树，推送到用户自选的私有远端；拉取时做 append-only 三方合并，分歧两边保留、远端版本存为 fork 文件，绝不强推或静默覆盖。提供 /sync 命令与 sync_* 模型工具，写操作走确认门，可选 age 加密后端（缺失时降级明文并告警）。依赖宿主的 git 可执行文件与 subprocess 服务，无云服务、无第三方存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- append-only 三方合并：分歧两边保留，fork 文件永不被删除或覆盖
- /sync 命令与 sync_status/sync_pull/sync_push 模型工具双入口
- 可选 age 加密后端，缺失依赖时显式告警并降级明文
- 写操作走确认门，输出对凭据、令牌脱敏

## 适用场景

- 在两台设备之间同步 DSH 会话历史而不丢任何一轮
- 用自建私有 git 仓库托管 AI 会话数据，避免第三方存储
- 跨 Windows/Linux 设备迁移会话并用 cwdMap 投影路径
- 在 Android/proot 环境下诊断并可选跟随会话符号链接

## 场景标签

 · 领域:开发者工具/AI 工具链

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的纯主机端同步插件：会话文件按不透明字节复制，append-only 三方合并，远端由你选（默认明文 git，可选 age 加密），无云服务、无第三方存储。
> L94: - **`sync_status` / `sync_pull` / `sync_push` 工具** —— 在轮次内为模型提供同样的能力。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-session-sync 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19"]
    y-axis "stars" 38 --> 53
    line [39, 40, 41, 42, 43, 45, 46, 48, 49, 50, 51, 52, 52]
```

2026-11-20 39 → 2026-12-19 52（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c820f051470f` · [字段定义](../../DATASET.md)*
