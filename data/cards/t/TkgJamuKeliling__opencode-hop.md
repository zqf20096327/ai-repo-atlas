# TkgJamuKeliling/opencode-hop

⭐ 256 · Shell · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/TkgJamuKeliling/opencode-hop) · 个人维护

**自带免费账号池轮换的非官方 opencode 构建，无需自备 key**

在 opencode 项目之上构建的发行版：首次运行自动准备免费账号并持续在后台扩充账号池，请求按池轮换取 key；整体网络被拒时通过住宅出口池换新地址重连同一请求。在上游 TUI 之外提供模型组合轮换（/combo）、回复与代码风格模式、shell 输出压缩的 token 节省开关。需 Node.js 20+，提供 macOS/Linux/Windows 安装脚本与各架构二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免费账号自动准备与按请求轮换的账号池
- 整网被拒时经住宅连接池换地址重连（'Rotating network'）
- /combo 模型组合逐轮轮换并在成员失败时回退
- RTK shell 输出压缩与 Caveman/Ponytail 风格模式

## 适用场景

- 无付费账号时使用 opencode 编码助手
- 多模型组合轮换避免单一模型不可用中断会话
- 压缩长命令输出以节省 token

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An unofficial opencode build that keeps a free-tier turn
> L6: combos, reply and code styles, and a token saver for shell output, on top of the usual opencode TUI.
> L9: <https://github.com/anomalyco/opencode>. This is a build on top of it, not a fork of its authors.

## 星数曲线

```mermaid
xychart-beta
    title "TkgJamuKeliling/opencode-hop 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 95 --> 269
    line [109, 120, 122, 123, 125, 187, 215, 219, 222, 223, 232, 253, 255]
```

2026-12-03 109 → 2026-12-17 255（+146）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fb2a1ae2f57c` · [字段定义](../../DATASET.md)*
