# todoforai/bridge

⭐ 97 · C · MIT · 推送 2026-11-27 · [GitHub](https://github.com/todoforai/bridge) · 组织维护

**把用户机器接入 TODOforAI 后端的 C 语言边缘代理运行时**

一个原生 C 编写的桥接运行时，通过 Noise 加密的 WebSocket 通道把用户本机、Firecracker 沙箱与云 VM 连接到 TODOforAI 后端，接受后端下发的命令并在 PTY 中执行。同一二进制内置 shell 助手：tfa-cat 让 agent 在终端查看图片与 PDF、实时 tail、通过后端中继连接手机的 adb。仅依赖 libc/libutil，make 编译约 190 KB；支持 Linux/macOS/Windows（ConPTY），提供工作区限制与 Landlock 隔离的可选设备策略，通过 login 流程做设备凭据供应与后端公钥固定。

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

- Noise_NX_25519 端到端加密 WebSocket 通道，无 TLS/OpenSSL 依赖
- 同一二进制跨 Linux/macOS/Windows，仅依赖 libc
- tfa-cat 内置助手让 agent 终端可携带图片与 PDF 到模型
- 扫描 .agents/skills 与 .claude/skills 发现 SKILL.md 技能

## 适用场景

- 让 AI agent 远程在本机或云 VM 的 shell 中执行命令
- 通过后端中继用 adb 远程连接手机
- 在 agent 运行环境中限制其只能访问指定工作区目录

## 场景标签

 · 领域:AI agent 基础设施/远程执行

## 证据(README 行号)

> L3: Native bridge runtime. Connects user machines, Firecracker sandboxes, and
> L16: commands from the backend over WebSocket and execute them." Everything
> L18: configured by the AI at the user's request by running commands through

## 星数曲线

```mermaid
xychart-beta
    title "todoforai/bridge 星数(近 25 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28"]
    y-axis "stars" 27 --> 103
    line [34, 35, 37, 39, 43, 44, 47, 48, 33, 67, 72, 74, 77, 78, 81, 84, 83, 87, 88, 90, 87, 92, 94, 97, 97]
```

2026-10-26 34 → 2026-11-28 97（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `16caf19d4777` · [字段定义](../../DATASET.md)*
