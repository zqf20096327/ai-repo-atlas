# PerryLink/dsh-session-sync

⭐ 52 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-session-sync) · [官网](https://www.npmjs.com/package/dsh-session-sync) · 个人维护 · 中文 README

**面向 DeepSeek Harness 用户的跨设备会话 git 同步插件**

dsh-session-sync 是 DeepSeek Harness 的主机端插件，将本地会话目录按字节镜像到用户自有的私有 git 远端，实现跨设备同步；冲突采用 append-only 三方合并，本地保留原路径、远端版本另存为 fork 文件，不执行 force-push。提供 /sync 命令与 sync_* 模型可调用工具，所有写入操作经确认门；支持可选 age 远端加密与跨平台 cwdMap 路径投影。要求 DSH 0.3.0-rc.4 至 0.4.0 与 Node 24.9+，声明为社区插件、与 DeepSeek 官方无关。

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

- 会话目录按不透明字节镜像到自有 git 远端，不解析内容、无模型调用开销
- append-only 三方合并保留分歧双方版本（fork 文件），绝不静默覆盖
- 可选 age 端到端远端加密，密钥缺失时显式告警并降级为明文
- cwdMap 跨平台路径投影与每轮结束自动推送、定时拉取

## 适用场景

- 在多台设备间同步我的 DSH agent 会话记录
- 避免双端同时改动同一会话时丢失历史轮次
- 用私有 git 仓库加 age 加密托管会话数据，不依赖第三方云服务

## 场景标签

 · 领域:开发者工具/会话数据同步

## 证据(README 行号)

> L23: `dsh-session-sync` 是面向 DeepSeek Harness 的纯主机端跨设备会话同步插件。它将 `$DSH_HOME/sessions` 按不透明字节镜像到专用 git 工作树并同步至你自己控制的私有 git 
> L64: |`sync_status`|是|否|模型可调用的镜像状态查询工具|
> L91: DSH `>=0.3.0-rc.4 <0.4.0-0` · Node `>=24.9.0 <25` · 协议 `harness-profile` · 许可证 `Apache-2.0`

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6a2c7d618967` · [字段定义](../../DATASET.md)*
