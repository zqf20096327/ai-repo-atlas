# todoforai/bridge

⭐ 137 · C · MIT · 推送 2026-12-18 · [GitHub](https://github.com/todoforai/bridge) · [官网](https://todofor.ai) · 组织维护

**给开发者把本机/云机接入 TODOforAI 后端的 C 边缘代理**

原生 C 编写的桥接运行时，通过 Noise 加密的 WebSocket 通道将用户机器、Firecracker 沙箱和云 VM 连接到 TODOforAI 后端，接受后端下发的命令并在本地 PTY 中执行。同一二进制内置 shell 助手：tfa-cat 让 agent 在终端查看图片与 PDF、live tail 流式显示、adb 连接手机；支持 SKILL.md 技能发现、Landlock 工作区限制策略、设备凭据 login 流程。构建仅需 libc，更新通过后端下发的 sha256 校验安装脚本完成。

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

- Noise_NX 端到端加密 WebSocket 通道，无需 TLS/OpenSSL，依赖仅 libc
- 同一二进制跨 Linux/macOS/Windows（ConPTY）运行
- tfa-cat 使 agent 终端可查看 PNG/JPEG/GIF/WebP/PDF（≤20MB）
- 扫描 .agents/skills 与 .claude/skills 发现 SKILL.md 技能

## 适用场景

- 把本地或云端机器接入 TODOforAI agent 后端执行命令
- 让 AI agent 在远端 shell 中查看图片和 PDF
- 对 agent 可访问的目录做工作区白名单限制

## 场景标签

 · 领域:AI agent 基础设施/远程执行

## 证据(README 行号)

> L18: Bridges are **islands by default.** One guaranteed capability: "accept
> L19: commands from the backend over WebSocket and execute them." Everything
> L6: Native bridge runtime. Connects user machines, Firecracker sandboxes, and

## 星数曲线

```mermaid
xychart-beta
    title "todoforai/bridge 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 82 --> 142
    line [88, 90, 87, 92, 94, 97, 98, 99, 103, 104, 107, 108, 110, 109, 112, 113, 112, 116, 125, 127, 131, 137]
```

2026-11-20 88 → 2026-12-19 137（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `22b439c90ba2` · [字段定义](../../DATASET.md)*
