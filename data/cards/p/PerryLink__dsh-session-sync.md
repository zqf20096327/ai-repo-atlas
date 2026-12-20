# PerryLink/dsh-session-sync

⭐ 51 · JavaScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-session-sync) · [官网](https://www.npmjs.com/package/dsh-session-sync) · 个人维护 · 中文 README

**DSH 会话跨设备 git 同步插件：冲突两边保留不丢失**

面向 DeepSeek Harness（DSH）的主机端社区插件：把 $DSH_HOME/sessions 会话文件按不透明字节镜像到专用 git 工作树，推送到用户自选的私有 git 远端，无云服务与第三方存储；可选 age 加密后端（加密缺失时显式告警并降级明文）。冲突采用 append-only 三方合并，分歧时两边都保留（远端版本存为 fork 文件），绝不强推或静默覆盖；提供 /sync 命令、sync_* 工具、自动模式与确认门，写操作需用户确认。需 git 可执行文件与 subprocess 服务，默认明文远端需自建私有仓库。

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

- append-only 三方合并：冲突两边保留，远端版本存为 fork 文件
- /sync 命令与 sync_status/sync_pull/sync_push 工具双界面
- 可选 age 加密后端，age 缺失时显式告警降级明文
- cwdMap 跨平台路径投影与符号链接诊断（Android/proot）

## 适用场景

- 在桌面与笔记本间同步 DeepSeek Harness 会话记录
- 多设备使用时避免会话冲突导致丢轮
- 把会话数据托管到自有 git 私仓而非云服务

## 场景标签

 · 领域:开发者工具/AI 会话管理

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的纯主机端同步插件：会话文件按不透明字节复制，append-only 三方合并，远端由你选（默认明文 git，可选 age 加密），无云服务、无第三方存储。
> L46: `dsh-session-sync` 把 DSH 会话存储（`$DSH_HOME/sessions`）镜像到一个专用 git 工作树，再同步到**你自己**控制的远端：没有云服务，没有第三方存储。会话文件按不透明字节复制，插件从不
> L95: - **append-only 冲突裁决** —— 会话日志是 append-only；任何分歧都会**两边都保留**（本地版本保留、远端版本留存为 fork 文件），绝不静默覆盖。分歧的会话还可在会话层面 fork。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-session-sync 星数(近 12 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-20"]
    y-axis "stars" 39 --> 53
    line [40, 41, 42, 43, 45, 46, 48, 49, 50, 51, 52, 51]
```

2026-11-21 40 → 2026-12-20 51（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `23fcd9e844dd` · [字段定义](../../DATASET.md)*
