# khalid-src/corv-client

⭐ 10 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/khalid-src/corv-client) · [官网](https://corvlayer.com) · 个人维护

**供 AI agent 与人使用的 SSH 执行层，按名连接远程执行命令**

Go 编写的单二进制 SSH 客户端，面向 agent 驱动的基础设施操作：连接按保存名称调用，密码与私钥存于本地加密 vault，不暴露在命令行或输出中；提供结构化 JSON 输出、幂等 run key 重试保护、长任务分离与按 run-id 恢复、日志截断限幅。人类侧提供交互式终端 UI 管理连接。跨 Linux/macOS/Windows，无守护进程安装；远程目标需 POSIX shell，不支持 Windows OpenSSH 服务器作为执行目标。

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

- agent 路径输出结构化 JSON，输出去噪并限制字节预算以避免耗尽上下文
- 调用方提供的 run key 提供变更命令的重放抑制
- 凭据加密存储于 DPAPI/Keychain/0600 key 文件，服务器端零安装
- 支持 ProxyJump 堡垒机、ssh-agent、known_hosts 校验与断点恢复作业

## 适用场景

- 让 AI 编码 agent 通过名称安全地远程执行运维命令
- 管理多台服务器的 SSH 连接配置与凭据
- 运行长时部署脚本并在断连后恢复输出

## 场景标签

 · 领域:基础设施/开发运维工具

## 证据(README 行号)

> L5: **The SSH execution layer for AI agents and humans.** A foundation for AI that manages infrastructure natively. Like
> L21: Corv is built for agent-driven infrastructure. It lets agents connect by name,
> L267: Corv is built for AI coding agents (Claude, Codex, and others). Ready-to-use

## 星数曲线

```mermaid
xychart-beta
    title "khalid-src/corv-client 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-25 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `514d1d27bbc6` · [字段定义](../../DATASET.md)*
