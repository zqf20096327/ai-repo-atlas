# malkafen/sx

⭐ 4 · Go · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/malkafen/sx) · 个人维护

**给人类和 AI agent 共用的 SSH 管理器与终端 UI**

面向 Linux/macOS 的 SSH 连接管理与终端 UI，单个静态 Go 二进制，底层使用系统 OpenSSH。为人类提供标签/分栏会话、加密密码库、租户分组、跳板机；为 AI agent 提供非交互命令行接口与 JSON 输出、并行执行、文件复制，密码经 askpass 传递而不暴露给 agent。Unison 模式支持与 agent 只读共享会话。安装途径为 Homebrew、release 二进制下载与 go install。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一套保存的主机可被人与 AI agent 共用，支持 JSON 输出与并行执行
- 加密密码库，密码经 askpass 传递，agent 不接触密码
- Unison 模式：与 agent 只读共享会话，agent 读取屏幕并建议命令
- 基于系统 OpenSSH 的单个静态 Go 二进制

## 适用场景

- 在终端里用标签/分栏管理多台服务器与跳板机
- 让 AI 编码 agent 通过命令行安全地操作保存的主机
- 将登录凭据集中存入加密库并按租户分组
- 与 agent 共享同一会话，人工确认其建议的命令

## 场景标签

 · 领域:开发者工具/运维终端

## 证据(README 行号)

> L3: **sx** is an SSH connection manager and terminal UI for Linux and macOS that works the same
> L12: - **For AI agents and automation:** the same saved hosts from the command line with plain
> L55: ## For AI agents

## 星数曲线

```mermaid
xychart-beta
    title "malkafen/sx 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-16 4 → 2026-12-17 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f89bfe377f47` · [字段定义](../../DATASET.md)*
