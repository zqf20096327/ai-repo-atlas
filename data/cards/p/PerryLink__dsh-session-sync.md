# PerryLink/dsh-session-sync

⭐ 52 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-session-sync) · [官网](https://www.npmjs.com/package/dsh-session-sync) · 个人维护 · 中文 README

**跨设备同步 DeepSeek Harness 会话的 git 镜像插件**

面向 DeepSeek Harness（DSH）的主机端社区插件：把 $DSH_HOME/sessions 会话文件按不透明字节镜像进专用 git 工作树并推送到用户自己的远端，无云服务与第三方存储。冲突采用 append-only 三方合并，分歧时两边都保留，远端版本存为 fork 文件，绝不强推或静默覆盖。提供 /sync 命令（status/diff/log/pull/push/prune）与 sync_status/sync_pull/sync_push 工具，0 模型调用；写操作走确认门，可选 age 加密后端，需自备私有 git 远端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话文件按不透明字节镜像到用户自控 git 远端，0 模型调用
- append-only 三方合并：分歧两边都保留，fork 文件永不删除或覆盖
- 可选 age 加密后端，缺失密钥时显式告警降级明文
- /sync 命令与 sync_* 工具双入口，写操作走确认门、无应答 fail-closed

## 适用场景

- 在两台设备间同步 DeepSeek Harness 的会话记录
- 担心会话被云服务上传时用私有 git 远端自托管同步
- 需要可选加密地备份会话日志并保证冲突不丢数据

## 场景标签

 · 领域:开发者工具/会话管理

## 证据(README 行号)

> L1: dsh-session-sync：两台设备把 $DSH_HOME/sessions 按不透明字节镜像进 git 工作树并提交，推送到你自己的远端；拉取时逐文件三方合并，分歧两边都留（远端版本存为 fork 文件），绝不 force-
> L9: 面向 DeepSeek Harness 的纯主机端同步插件：会话文件按不透明字节复制，append-only 三方合并，远端由你选（默认明文 git，可选 age 加密），无云服务、无第三方存储。
> L93: |**挂载组件**|`/sync` 命令（`status`/`diff`/`log`/`pull`/`push`/`help`）与 3 个工具（`sync_status`、`sync_pull`、`sync_push`），纯主机侧

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-session-sync 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 41 --> 53
    line [42, 43, 45, 46, 48, 49, 50, 51, 52, 51, 52]
```

2026-11-24 42 → 2026-12-23 52（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ab700f3d05fd` · [字段定义](../../DATASET.md)*
