# todoforai/bridge

⭐ 131 · C · MIT · 推送 2026-12-17 · [GitHub](https://github.com/todoforai/bridge) · [官网](https://todofor.ai) · 组织维护

**将本机/沙箱/云 VM 接入 TODOforAI 后端的 C 编写边缘代理**

以 C 编写的原生桥接运行时，通过 Noise 加密 WebSocket（无 TLS，Noise_NX 握手）把用户机器、Firecracker 沙箱和云 VM 连到 TODOforAI 后端，接受后端下发的命令并在 PTY 中执行。同一二进制内置 shell 助手：tfa-cat 让 agent 在终端查看图片与 PDF、实时 tail、连接手机的 adb connect；支持 SKILL.md 技能发现、工作区隔离策略与 Landlock 沙箱（Linux 6.2+）。仅依赖 libc/libutil，make 构建；支持 Linux/macOS/Windows（ConPTY）。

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

- Noise_NX 端到端加密 WebSocket，替换 TLS，crypto 内嵌于二进制
- 单二进制包含 PTY 中继、tfa-cat 图片/PDF 附加、实时 tail、adb 中继
- 默认工作区隔离 + Linux Landlock 沙箱策略
- 扫描 .agents/skills 与 .claude/skills 中的 SKILL.md 供 agent 发现

## 适用场景

- 让 TODOforAI agent 在我的本地机器或云 VM 上执行命令
- 在 agent 终端里向模型展示截图和 PDF
- 限制 agent 只能访问指定工作区目录

## 场景标签

 · 领域:AI agent 基础设施/远程控制

## 证据(README 行号)

> L3: Native bridge runtime. Connects user machines, Firecracker sandboxes, and
> L16: commands from the backend over WebSocket and execute them." Everything
> L18: configured by the AI at the user's request by running commands through

## 星数曲线

```mermaid
xychart-beta
    title "todoforai/bridge 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 83 --> 135
    line [88, 90, 87, 92, 94, 97, 98, 99, 103, 104, 107, 108, 110, 109, 112, 113, 112, 116, 125, 127, 131]
```

2026-11-19 88 → 2026-12-18 131（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `1bb9e4b12f5f` · [字段定义](../../DATASET.md)*
