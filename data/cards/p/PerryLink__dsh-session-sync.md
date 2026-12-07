# PerryLink/dsh-session-sync

⭐ 49 · JavaScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/PerryLink/dsh-session-sync) · [官网](https://www.npmjs.com/package/dsh-session-sync) · 个人维护 · 中文 README

**跨设备同步 DeepSeek Harness 会话的 git 镜像插件**

面向 DeepSeek Harness（DSH）的主机端插件：把 $DSH_HOME/sessions 按不透明字节镜像进专用 git 工作树，推送到用户自选远端，无云服务与第三方存储。冲突走 append-only 三方合并，分歧两边都保留（远端版本存为 fork 文件），不强制推送。提供 /sync 命令与 sync_* 工具、可选 age 加密后端、写操作确认门与输出脱敏。依赖 git 可执行文件与 subprocess 服务，Node 版本 ^22.19.0||>=24.9.0。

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

- append-only 三方合并，冲突两边都保留为 fork 文件，绝不 force-push
- /sync 命令（status/diff/log/pull/push）与模型可调用的 sync_* 工具
- 可选 age 加密后端，缺失时显式告警并降级明文
- cwd 投影表支持 Windows↔Linux 跨平台会话恢复

## 适用场景

- 在两台设备之间同步 DeepSeek Harness 的会话记录
- 需要保留冲突双方、不接受静默覆盖的会话备份
- 把会话同步到自己控制的私有 git 仓库并可选加密

## 场景标签

 · 领域:开发者工具/模型工具链

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的纯主机端同步插件：会话文件按不透明字节复制，append-only 三方合并，远端由你选（默认明文 git，可选 age 加密），无云服务、无第三方存储。
> L40: `dsh-session-sync` 把 DSH 会话存储（`$DSH_HOME/sessions`）镜像到一个专用 git 工作树，再同步到**你自己**控制的远端：没有云服务，没有第三方存储。会话文件按不透明字节复制，插件从不
> L87: - **`/sync` 命令** —— `status`（分支、脱敏后的远端、领先/落后、未提交文件、fork 文件）、`diff`、`log`、`pull`、`push`、`help`。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-session-sync 星数(近 19 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07"]
    y-axis "stars" 19 --> 51
    line [21, 28, 29, 30, 32, 33, 34, 35, 37, 39, 40, 41, 42, 43, 45, 46, 48, 49, 49]
```

2026-11-07 21 → 2026-12-07 49（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `66b537c9f957` · [字段定义](../../DATASET.md)*
