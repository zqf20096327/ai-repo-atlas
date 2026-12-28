# PerryLink/dsh-session-sync

⭐ 54 · JavaScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-session-sync) · [官网](https://www.npmjs.com/package/dsh-session-sync) · 个人维护 · 中文 README

**面向 DSH 用户的跨设备 DeepSeek 会话 git 同步插件**

DeepSeek Harness（DSH）的主机端会话同步插件：将 $DSH_HOME/sessions 目录按不透明字节镜像到专用 git 工作树，推送至用户自有的私有 git 远端，不依赖第三方云服务。同步采用 append-only 三方合并，冲突时保留双方版本（远端存为 fork 文件），绝不静默覆盖；提供 /sync 命令与 sync_* 模型工具，支持可选 age 端到端加密、跨平台 cwdMap 路径投影、自动推拉与确认门机制。要求 DSH 0.4.x 与 Node 24.x。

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

- 不透明字节镜像，零解析兼容宿主格式演进
- append-only keep-both 合并，冲突远端版本存为 fork 文件
- 可选 age 端到端加密远端存储
- 写操作均经确认门，凭据脱敏且无密钥保存

## 适用场景

- 多台电脑之间同步 DeepSeek Harness 会话记录
- 通过私有 git 远端备份会话且不想上传第三方云
- Windows 与 Linux 设备间恢复会话的工作目录路径

## 场景标签

 · 领域:开发者工具/会话同步

## 证据(README 行号)

> L23: `dsh-session-sync` 是面向 DeepSeek Harness 的纯主机端跨设备会话同步插件。它将 `$DSH_HOME/sessions` 按不透明字节镜像到专用 git 工作树并同步至你自己控制的私有 git 
> L60: ## 命令、工具与界面

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-session-sync 星数(近 11 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-28"]
    y-axis "stars" 44 --> 55
    line [45, 46, 48, 49, 50, 51, 52, 51, 52, 53, 54]
```

2026-11-29 45 → 2026-12-28 54（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5da5ad71ece4` · [字段定义](../../DATASET.md)*
