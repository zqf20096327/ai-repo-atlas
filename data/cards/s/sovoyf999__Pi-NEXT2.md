# sovoyf999/Pi-NEXT2

⭐ 5 · JavaScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/sovoyf999/Pi-NEXT2) · 个人维护 · 中文 README

**在 Android 手机本地运行官方 Pi 编码 agent 的工作站应用**

把官方 Pi 编码 agent 以侧载 APK 形式跑在 Android 8+ 设备本地：内置 Node 运行时与 bash/git/curl/jq/Python/ffmpeg 组件（首次启动解压约 335 MB），agent 在应用私有工作区读写文件、执行命令、跑构建，工具调用逐条确认，文件、会话与密钥均留在设备上。提供多会话并行、子代理拆分、MCP 服务器管理、技能面板、终端、用量统计与备份。构建需 JDK 21 与 Android SDK 37。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行 Pi agent：运行时、文件、会话、密钥全部在设备本地，不上传文件
- 多会话并行（最多 5 槽位）与子代理模式（最多 3 个并行执行）
- MCP 服务器管理器、技能面板（SKILL.md）与长期记忆 MEMORY.md
- 内置 Termux 组件库：必装基础库 55 个 + 可选工具 171 个，下载源可切换

## 适用场景

- 通勤或没有电脑时用手机改代码、查日志、跑脚本
- 把手机当 Linux 小机器写 Python、转码、处理文档
- 多个会话并行处理不同编码任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Pi-NEXT 在手机上直接运行官方 Pi 编码 agent。运行时、文件、会话、密钥全部在
> L8: 设备本地：agent 在应用私有工作区里读写文件、执行命令、跑构建、处理媒体，模型只负责思考，
> L39: 1. 从 Releases 下载 APK 并安装

## 星数曲线

```mermaid
xychart-beta
    title "sovoyf999/Pi-NEXT2 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-21 5 → 2026-12-22 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `b6dec142c8d8` · [字段定义](../../DATASET.md)*
