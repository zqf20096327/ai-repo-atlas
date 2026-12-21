# PerryLink/dsh-session-sync

⭐ 51 · JavaScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/PerryLink/dsh-session-sync) · [官网](https://www.npmjs.com/package/dsh-session-sync) · 个人维护 · 中文 README

**给 DeepSeek Harness 用户的跨设备会话同步插件**

面向 DeepSeek Harness（DSH）的纯主机端插件：把 $DSH_HOME/sessions 按不透明字节镜像到专用 git 工作树，推送到用户自建的远端仓库；拉取时逐文件三方合并，分歧时两边都保留（远端版本存为 fork 文件），不使用 force-push。提供 /sync 命令与 sync_* 工具、可选 age 加密后端、自动推拉模式与确认门机制。依赖 git 可执行文件；默认后端为明文，需用户使用私有远端仓库。通过 dsh plugin 命令安装，无构建步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- append-only 三方合并：分歧两边都保留，远端版本存为 fork 文件
- 镜像会话为用户自控的 git 仓库，无云服务与第三方存储
- 可选 age 加密后端，缺失时显式告警并降级明文
- /sync 命令与 sync_status/pull/push/prune 工具双入口

## 适用场景

- 在两台设备之间同步 DeepSeek Harness 的会话记录
- 担心同步覆盖数据，需要冲突时保留双方版本
- 把会话备份到自己的私有 git 远端
- 跨 Windows/Linux 设备迁移会话并用 cwdMap 投影路径

## 场景标签

 · 领域:开发者工具/会话同步

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的纯主机端同步插件：会话文件按不透明字节复制，append-only 三方合并，远端由你选（默认明文 git，可选 age 加密），无云服务、无第三方存储。
> L46: `dsh-session-sync` 把 DSH 会话存储（`$DSH_HOME/sessions`）镜像到一个专用 git 工作树，再同步到**你自己**控制的远端：没有云服务，没有第三方存储。会话文件按不透明字节复制，插件从不
> L291: - **依赖 git。** 插件需要 `git` 可执行文件与 `subprocess` 服务；没有它们时同步操作会给出明确原因失败（profile 仍可启动）。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-session-sync 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 40 --> 53
    line [41, 42, 43, 45, 46, 48, 49, 50, 51, 52, 51, 51]
```

2026-11-22 41 → 2026-12-21 51（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f5b18ab1b762` · [字段定义](../../DATASET.md)*
