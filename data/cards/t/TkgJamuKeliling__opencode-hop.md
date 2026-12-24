# TkgJamuKeliling/opencode-hop

⭐ 264 · JavaScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/TkgJamuKeliling/opencode-hop) · 个人维护

**免费账号池轮换的 opencode 非官方构建，免带 key**

在 opencode 之上构建的非官方发行版：首次运行自动准备免费账号，从账号池按请求轮换 key，配额耗尽自动跳过；全网被拒时经住宅代理池换新网络重连同一请求。TUI 内附加模型组合轮替（成员失败自动回退）、Caveman/Ponytail 回复与代码风格、RTK shell 输出压缩。依赖 Node.js 20+（账号助手），提供 macOS/Linux/Windows 安装脚本与手动安装包，二进制安装到 ~/.local/bin。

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

- 免费账号池按请求轮换，配额耗尽自动跳过
- 被拒时经住宅连接池换网络重发同一请求
- /combo 模型组合逐成员轮替并自动回退
- RTK 在模型读取前压缩 shell 输出以省 token

## 适用场景

- 不想自带账号/密钥直接使用 opencode TUI
- 免费配额频繁耗尽时保持会话连续
- 多个模型间做故障回退的编码会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An unofficial opencode build that keeps a free-tier turn
> L6: combos, reply and code styles, and a token saver for shell output, on top of the usual opencode TUI.
> L8: All credit for the editor, the TUI and the whole foundation goes to the opencode project —

## 星数曲线

```mermaid
xychart-beta
    title "TkgJamuKeliling/opencode-hop 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 94 --> 279
    line [109, 120, 122, 123, 125, 187, 215, 219, 222, 223, 232, 253, 255, 256, 257, 258, 260, 262, 264]
```

2026-12-03 109 → 2026-12-24 264（+155）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7e0652351c09` · [字段定义](../../DATASET.md)*
