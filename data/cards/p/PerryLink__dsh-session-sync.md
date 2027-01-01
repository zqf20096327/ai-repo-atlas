# PerryLink/dsh-session-sync

⭐ 57 · JavaScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-session-sync) · [官网](https://www.npmjs.com/package/dsh-session-sync) · 个人维护 · 中文 README

**DeepSeek Harness 跨设备会话同步插件：git 镜像、冲突双留**

面向 DeepSeek Harness（DSH）的主机端会话同步插件：将 $DSH_HOME/sessions 按不透明字节镜像到专用 git 工作树并推送至用户自控的私有 git 远端，无需第三方云服务。分歧采用 append-only 三方合并，远端版本存为 fork 文件而非覆盖；支持可选 age 端到端加密、跨平台 cwdMap 路径投影、自动推送/定时拉取，每次写入前经确认门。前置条件为配置免交互 SSH 或 Git Credential Manager。通过 dsh plugin 命令安装，Apache-2.0 许可。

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

- 不透明字节镜像，零解析 JSONL/zstd，无额外模型调用
- append-only keep-both 合并：远端版本存为 fork 文件，不覆盖不 force-push
- 可选 age 远端加密与跨平台 cwdMap 路径投影
- 提供 /sync 命令与 sync_* 工具，写入操作均经确认门

## 适用场景

- 多台设备间同步 DeepSeek Harness 的会话记录
- 担心云服务隐私，想用自控私有 git 仓库存会话
- 双端同时修改会话后需要保留双方版本不丢数据
- Windows 与 Linux 间恢复会话时需要路径映射

## 场景标签

 · 领域:开发者工具/agent 会话管理

## 证据(README 行号)

> L27: `dsh-session-sync` 是面向 DeepSeek Harness 的纯主机端跨设备会话同步插件。它将 `$DSH_HOME/sessions` 按不透明字节镜像到专用 git 工作树并同步至你自己控制的私有 git 
> L118: `dsh-session-sync` 是 PerryLink DSH 插件家族成员，可与记忆、备份与工作流插件协同使用。完整 99 个插件目录见 docs/family.md。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-session-sync 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 47 --> 58
    line [48, 49, 50, 51, 52, 51, 52, 53, 54, 57, 57]
```

2026-12-02 48 → 2027-01-01 57（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d69b6a41b5cf` · [字段定义](../../DATASET.md)*
