# todoforai/bridge

⭐ 160 · C · MIT · 推送 2027-01-01 · [GitHub](https://github.com/todoforai/bridge) · [官网](https://todofor.ai) · 组织维护

**将本机/沙箱/云 VM 接入 TODOforAI 后端的 C 语言边缘 agent**

原生 C 编写的桥接运行时，通过 Noise_NX 加密 WebSocket（无 TLS/OpenSSL，monocypher 内嵌）把用户机器、Firecracker 沙箱和云 VM 连接到 TODOforAI 后端，接受后端命令并在本地 PTY 中执行。同一二进制内含 tfa-cat（向模型展示图像/PDF）、实时 tail、adb 手机连接等 shell 助手，并扫描 .agents/.claude/skills 下的 SKILL.md 供 agent 发现。所有命令与输入在本地记录日志（0600 权限，20 MB 轮转），设备凭据经 login 流程配置，支持 workspace 限制与 Landlock 隔离。仅依赖 libc/libutil，make 构建约 190 KB。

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

- Noise_NX_25519_ChaChaPoly 加密 WebSocket 通道，无 TLS/OpenSSL 依赖
- 同一二进制跨 Linux/macOS/Windows 运行，含 tfa-cat 图像/PDF 展示与 adb 中继
- 本地命令日志不可被后端关闭，支持 Landlock 工作区隔离
- 自动发现 .agents/.claude/skills 下的 SKILL.md 技能文件

## 适用场景

- 让远程 AI agent 在我的机器上执行 shell 命令
- 让 agent 在终端中查看截图和 PDF 文件
- 通过后端中继连接管理我的手机（adb）
- 为 agent 配置本地 SKILL.md 技能目录

## 场景标签

 · 领域:AI Agent 基础设施/远程控制

## 证据(README 行号)

> L6: Native bridge runtime. Connects user machines, Firecracker sandboxes, and
> L7: cloud VMs to the TODOforAI backend over an encrypted WebSocket channel.
> L19: commands from the backend over WebSocket and execute them." Everything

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `5cd865faa82c` · [字段定义](../../DATASET.md)*
