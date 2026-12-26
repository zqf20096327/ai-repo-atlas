# PerryLink/dsh-session-sync

⭐ 53 · JavaScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/PerryLink/dsh-session-sync) · [官网](https://www.npmjs.com/package/dsh-session-sync) · 个人维护 · 中文 README

**DeepSeek Harness 会话跨设备 git 同步插件，冲突两边保留**

面向 DeepSeek Harness 的纯主机端插件：将 `$DSH_HOME/sessions` 按不透明字节镜像到专用 git 工作树并推送至用户自有的私有 git 远端，不解析会话内容、不调用模型。分歧采用 append-only 三方合并，远端版本存为 fork 文件并触发通知，不执行 force-push/reset/rebase；支持可选 age 端到端加密与跨平台 cwdMap 路径投影。所有写操作经确认门，凭据与远端 URL 脱敏输出。通过 dsh plugin 命令安装，兼容 DSH 0.4.x 与 Node 24。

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

- 会话按物理字节镜像，不解析 JSONL/zstd，零模型调用开销
- append-only 三方合并：分歧保留双方版本为 fork 文件
- 可选 age 加密后端，缺密钥时显式告警并降级为明文 git
- 提供 /sync 命令与 sync_* 模型可调用工具，含确认门机制

## 适用场景

- 多台设备上使用 DeepSeek Harness 并同步会话历史
- 用自己的私有 git 远端备份会话，不经第三方云服务
- Windows 与 Linux 间恢复会话时投影路径前缀

## 场景标签

 · 领域:开发者工具/会话同步

## 证据(README 行号)

> L23: `dsh-session-sync` 是面向 DeepSeek Harness 的纯主机端跨设备会话同步插件。它将 `$DSH_HOME/sessions` 按不透明字节镜像到专用 git 工作树并同步至你自己控制的私有 git 
> L91: DSH `>=0.4.0-alpha.1 <0.5.0-0` · Node `>=24.9.0 <25` · 协议 `harness-profile` · 许可证 `Apache-2.0`

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-session-sync 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 44 --> 54
    line [45, 46, 48, 49, 50, 51, 52, 51, 52, 53, 53]
```

2026-11-27 45 → 2026-12-26 53（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `f2e10512538f` · [字段定义](../../DATASET.md)*
