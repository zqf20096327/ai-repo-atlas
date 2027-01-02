# todoforai/bridge

⭐ 160 · C · MIT · 推送 2027-01-01 · [GitHub](https://github.com/todoforai/bridge) · [官网](https://todofor.ai) · 组织维护

**把本地机器/沙箱/云 VM 接入 TODOforAI 后端的 C 边缘代理运行时**

TODOforAI 生态的边缘运行时：用 C 编写，通过 Noise_NX 加密 WebSocket 连接用户机器、Firecracker 沙箱与云 VM 到 TODOforAI 后端，接受并执行后端下发的命令（PTY 会话的 exec/input/resize/signal/kill）。同一二进制内置 tfa-cat（让 agent 在终端查看图片/PDF）、实时 tail、adb 手机连接等 shell 助手，并通过扫描 .agents/skills 与 .claude/skills 目录发现 SKILL.md 技能。设计上默认只保证命令执行一条能力，其余按需配置；本机命令日志常开。依赖仅 libc/libutil，make 编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Noise_NX（ChaChaPoly/BLAKE2b）加密 WebSocket 通道，无 TLS/OpenSSL 依赖
- 单一二进制多平台（Linux/macOS/Windows ConPTY），仅依赖 libc
- tfa-cat 让终端中的 AI agent 读取 PNG/JPEG/GIF/WebP/PDF 并附加到运行结果
- 扫描 .agents/skills 与 .claude/skills 的 SKILL.md 技能发现机制

## 适用场景

- 让云端 AI agent 安全地在我的本地机器执行命令
- 在 Firecracker 沙箱或云 VM 中部署受后端管理的 agent 执行环境
- 通过 adb 中继让 agent 操作我的手机

## 场景标签

 · 领域:AI 代理基础设施/远程执行

## 证据(README 行号)

> L6: Native bridge runtime. Connects user machines, Firecracker sandboxes, and
> L18: Bridges are **islands by default.** One guaranteed capability: "accept
> L141: Small tools the agent uses inside its bash, built into the bridge binary — no

## 星数曲线

```mermaid
xychart-beta
    title "todoforai/bridge 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 98 --> 164
    line [103, 104, 107, 108, 110, 109, 112, 113, 112, 116, 125, 127, 131, 137, 138, 139, 141, 142, 145, 144, 146, 147, 149, 156, 159, 159]
```

2026-12-03 103 → 2027-01-02 159（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `ac3042aaa472` · [字段定义](../../DATASET.md)*
