# todoforai/bridge

⭐ 145 · C · MIT · 推送 2026-12-23 · [GitHub](https://github.com/todoforai/bridge) · [官网](https://todofor.ai) · 组织维护

**把用户机器接入 TODOforAI 后端的 C 边缘代理**

以原生 C 编写的桥接运行时，通过 Noise 加密 WebSocket（无 TLS，monocypher 自带）将本机、Firecracker 沙箱或云 VM 连到 TODOforAI 后端，接受后端下发的命令并在 PTY 中执行。同一二进制内置 shell 助手：tfa-cat 让 AI 代理在终端查看图片与 PDF、实时 tail、经后端中继的 adb 连接手机；并按 SKILL.md 约定扫描 .agents/.claude 技能目录。仅需 libc 构建，更新经后端 RUN 通道执行 sha256 校验的安装脚本。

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

- Noise_NX 加密 WebSocket 通道（TCP→WS→Noise→JSON），加密库内嵌、无 OpenSSL 依赖
- 同一二进制跨 Linux/macOS/Windows（ConPTY），动态构建约 190 KB
- tfa-cat 使终端代理可向模型附图 PNG/JPEG/GIF/WebP/PDF
- 默认岛式设计：仅保证命令执行，其余能力由 AI 按需经同一通道配置

## 适用场景

- 让 TODOforAI 云端代理在我的本机/沙箱/云 VM 中执行 shell 命令
- 在 AI 代理的终端里直接展示图片和 PDF 给模型
- 通过后端中继远程连接自己的 Android 手机

## 场景标签

 · 领域:AI 基础设施/代理运行时

## 证据(README 行号)

> L6: Native bridge runtime. Connects user machines, Firecracker sandboxes, and
> L19: commands from the backend over WebSocket and execute them." Everything
> L43: - `exec` / `input` / `resize` / `signal` / `kill` (← server)

## 星数曲线

```mermaid
xychart-beta
    title "todoforai/bridge 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 87 --> 150
    line [92, 94, 97, 98, 99, 103, 104, 107, 108, 110, 109, 112, 113, 112, 116, 125, 127, 131, 137, 138, 139, 141, 142, 145]
```

2026-11-25 92 → 2026-12-24 145（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `b6d632cbfa5a` · [字段定义](../../DATASET.md)*
