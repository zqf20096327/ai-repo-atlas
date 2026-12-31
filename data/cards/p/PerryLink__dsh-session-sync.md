# PerryLink/dsh-session-sync

⭐ 57 · JavaScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/PerryLink/dsh-session-sync) · [官网](https://www.npmjs.com/package/dsh-session-sync) · 个人维护 · 中文 README

**为 DSH 会话提供跨设备 git 镜像同步的插件**

面向 DeepSeek Harness 的纯主机端插件：把 $DSH_HOME/sessions 按不透明字节镜像到专用 git 工作树并推送至用户自有的私有 git 远端，不解析会话内容、不依赖第三方云服务。冲突采用 append-only 三方合并，远端版本存为 fork 文件，不执行 force-push/reset/rebase；支持可选 age 端到端加密、跨平台 cwdMap 路径投影、自动推送与定时拉取，所有写入同步经确认门且远端 URL 凭据脱敏。要求 DSH >=0.4.0-rc.1 与 Node 24+。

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

- append-only 三方合并：分歧保留双方版本，绝不静默覆盖
- 可选 age 远端加密，密钥缺失时显式告警并降级为明文 git
- 跨平台 cwdMap 路径前缀投影（Windows ↔ Linux）
- /sync 命令与 sync_* 模型可调用工具，带确认门与路径收容校验

## 适用场景

- 在多台设备之间同步 DeepSeek Harness 的 agent 会话记录
- 用自己控制的私有 git 仓库保存会话而不上传第三方云服务
- 跨 Windows/Linux 设备恢复同一会话的工作路径

## 场景标签

 · 领域:AI Agent 工具链/开发者工具

## 证据(README 行号)

> L27: `dsh-session-sync` 是面向 DeepSeek Harness 的纯主机端跨设备会话同步插件。它将 `$DSH_HOME/sessions` 按不透明字节镜像到专用 git 工作树并同步至你自己控制的私有 git 
> L101: DSH `>=0.4.0-rc.1 <0.5.0-0` · Node `>=24.9.0 <25 || >=26.13.1` · 协议 `harness-profile` · 许可证 `Apache-2.0`

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-session-sync 星数(近 11 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-31"]
    y-axis "stars" 45 --> 58
    line [46, 48, 49, 50, 51, 52, 51, 52, 53, 54, 57]
```

2026-12-01 46 → 2026-12-31 57（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `72f00acfdec1` · [字段定义](../../DATASET.md)*
