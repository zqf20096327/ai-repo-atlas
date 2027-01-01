# todoforai/bridge

⭐ 159 · C · MIT · 推送 2026-12-31 · [GitHub](https://github.com/todoforai/bridge) · [官网](https://todofor.ai) · 组织维护

**将用户机器接入 TODOforAI 后端的 C 边缘代理，供 AI 执行命令**

以原生 C 编写的桥接运行时，通过 Noise 加密 WebSocket（无 TLS，monocypher/blake2b 内置）把用户机器、Firecracker 沙箱与云 VM 连接到 TODOforAI 后端，接受后端下发的命令并通过 forkpty PTY 会话执行。同一二进制内置 shell 助手：tfa-cat 让 agent 在终端查看图像/PDF、live tail 实时显示输出、adb 中继连接手机。设计上默认仅具备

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

- Noise_NX 加密 WebSocket 通道，无需 TLS/OpenSSL，二进制仅依赖 libc
- 同一二进制跨 Linux/macOS/Windows 运行（Windows 经 ConPTY）
- tfa-cat 支持 PNG/JPEG/GIF/WebP/PDF 作为附件传给模型
- 扫描 .agents/skills 与 .claude/skills 发现 SKILL.md 技能
- 工作区隔离与 Landlock jail 的设备策略

## 适用场景

- 让 AI agent 远程在自己机器/沙箱/云 VM 上执行终端命令
- 在 agent 的终端里把截图或 PDF 交给模型查看
- 通过后端中继从任意网络连接自己的手机（adb）

## 场景标签

 · 领域:AI agent 基础设施/远程控制

## 证据(README 行号)

> L6: Native bridge runtime. Connects user machines, Firecracker sandboxes, and
> L18: Bridges are **islands by default.** One guaranteed capability: "accept
> L19: commands from the backend over WebSocket and execute them." Everything

## 星数曲线

```mermaid
xychart-beta
    title "todoforai/bridge 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 93 --> 165
    line [99, 103, 104, 107, 108, 110, 109, 112, 113, 112, 116, 125, 127, 131, 137, 138, 139, 141, 142, 145, 144, 146, 147, 149, 156, 159]
```

2026-12-02 99 → 2027-01-01 159（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `93ffafa1e3be` · [字段定义](../../DATASET.md)*
