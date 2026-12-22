# todoforai/bridge

⭐ 141 · C · MIT · 推送 2026-12-21 · [GitHub](https://github.com/todoforai/bridge) · [官网](https://todofor.ai) · 组织维护

**把用户机器接入 TODOforAI 后端的 C 边缘代理运行时**

单一 C 二进制的桥接运行时，通过 Noise_NX 加密 WebSocket（无 TLS/OpenSSL，monocypher + BLAKE2b 内嵌）将用户本机、Firecracker 沙箱与云 VM 连接到 TODOforAI 后端，接收 exec/resize/signal 等命令并在 PTY 中执行。同一二进制内置 agent shell 助手：tfa-cat 让 AI agent 在终端查看图像与 PDF、live tail 实时显示、adb 连接手机。仅依赖 libc/libutil，make 编译，支持 Linux/macOS/Windows（ConPTY），更新由服务端经现有 RUN 通道推送 sha256 校验的安装脚本完成。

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

- Noise_NX_25519_ChaChaPoly_BLAKE2b 加密 WebSocket，无需 TLS/OpenSSL
- 仅依赖 libc，单一二进制跨 Linux/macOS/Windows 运行
- tfa-cat 支持向模型展示 PNG/JPEG/GIF/WebP/PDF
- 扫描 .agents/skills 与 .claude/skills 中的 SKILL.md 技能

## 适用场景

- 让 TODOforAI agent 远程在我的机器上执行命令
- agent 在终端里查看截图或 PDF 附件
- 通过后端 ADB 中继连接手机设备

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: Native bridge runtime. Connects user machines, Firecracker sandboxes, and
> L18: Bridges are **islands by default.** One guaranteed capability: "accept
> L19: commands from the backend over WebSocket and execute them." Everything

## 星数曲线

```mermaid
xychart-beta
    title "todoforai/bridge 星数(近 23 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 82 --> 146
    line [87, 92, 94, 97, 98, 99, 103, 104, 107, 108, 110, 109, 112, 113, 112, 116, 125, 127, 131, 137, 138, 139, 141]
```

2026-11-23 87 → 2026-12-22 141（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `e8dad3c95b38` · [字段定义](../../DATASET.md)*
