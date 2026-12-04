# PerryLink/dsh-session-sync

⭐ 49 · JavaScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/PerryLink/dsh-session-sync) · [官网](https://www.npmjs.com/package/dsh-session-sync) · 组织维护 · 中文 README

**给 DeepSeek Harness 用户的跨设备会话同步插件**

面向 DeepSeek Harness 的主机端插件：把 $DSH_HOME/sessions 按不透明字节镜像进专用 git 工作树并推送到用户自己的远端；拉取时逐文件做 append-only 三方合并，分歧时两边都保留（远端版本存为 fork 文件），绝不强推或静默覆盖。提供 /sync 命令与 sync_status/sync_pull/sync_push 工具，写操作经确认门，可选 age 加密后端。需要 git 可执行文件与 subprocess 服务，无云服务。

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

- append-only 三方合并：分歧两边都留，fork 文件永不被删除或覆盖
- /sync 命令与 sync_* 工具两套同步入口，写操作走确认门
- 可选 backend: encrypted 的 age 加密，缺失时显式告警并降级明文
- cwdMap 路径投影支持 Windows↔Linux 跨平台会话恢复

## 适用场景

- 在两台设备之间同步 DeepSeek Harness 会话记录
- 用自己控制的私有 git 仓库存放会话，不经第三方云服务
- 需要对会话远端副本做加密同步的场景

## 场景标签

 · 领域:开发者工具/AI Agent 会话管理

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的纯主机端同步插件：会话文件按不透明字节复制，append-only 三方合并，远端由你选（默认明文 git，可选 age 加密），无云服务、无第三方存储。
> L40: `dsh-session-sync` 把 DSH 会话存储（`$DSH_HOME/sessions`）镜像到一个专用 git 工作树，再同步到**你自己**控制的远端：没有云服务，没有第三方存储。会话文件按不透明字节复制，插件从不
> L87: - **`/sync` 命令** —— `status`（分支、脱敏后的远端、领先/落后、未提交文件、fork 文件）、`diff`、`log`、`pull`、`push`、`help`。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-session-sync 星数(近 20 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 19 --> 51
    line [26, 21, 28, 29, 30, 32, 33, 34, 35, 37, 39, 40, 41, 42, 43, 45, 46, 48, 49, 49]
```

2026-11-01 26 → 2026-12-04 49（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `9b10bb550635` · [字段定义](../../DATASET.md)*
