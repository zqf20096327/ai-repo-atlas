# NeonMedusa/SkyNet

⭐ 14 · Zig · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/NeonMedusa/SkyNet) · 个人维护 · 中文 README

**Zig 编写的单二进制 TUI AI 编码助手，内置 9 个工具**

用 Zig 0.17 编写的终端 AI 编码助手，提供 read/write/edit/shell/grep/glob/ls/cd/webfetch 九个工具，支持流式对话、思考块、SQLite 会话持久化、工具输出折叠、上下文压缩与 prompt 缓存亲和；CLI 与 TUI 共用同一套 agent 逻辑。以单个静态二进制发布（ReleaseFast 约 4 MB），无需运行时；代理为显式启用模型，程序不自行注入代理环境。README 免责声明明确指出无工具权限系统与沙箱、以用户账号完整权限运行，且提供商与模型仅做过极有限实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单个静态二进制约 4 MB，无需运行时，内存占用 30 MB 以内
- 9 个工具（read/write/edit/shell/grep/glob/ls/cd/webfetch）与流式对话、思考块
- SQLite 持久化、上下文压缩、prompt 缓存亲和
- 18 家内置提供商预设，代理按次显式启用，程序剔除环境代理变量

## 适用场景

- 在终端用对话方式读写文件、执行 shell 命令完成编码任务
- 通过 CLI 的 ask 子命令无界面发送一轮对话
- 在 Windows/WSL 环境下使用便携式 AI 编码助手

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: 用 Zig 0.17 写的 TUI AI 编码助手，仿照 pi 提供 9 个工具（read / write / edit / shell / grep / glob / ls / cd / webfetch）：
> L7: CLI 与 TUI 共用同一套 agent 逻辑。

## 星数曲线

```mermaid
xychart-beta
    title "NeonMedusa/SkyNet 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-09", "2026-12-10", "2026-12-30"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-01 12 → 2026-12-30 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `405117a7ca1a` · [字段定义](../../DATASET.md)*
