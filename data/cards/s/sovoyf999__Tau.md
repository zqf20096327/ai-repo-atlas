# sovoyf999/Tau

⭐ 5 · JavaScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/sovoyf999/Tau) · 个人维护 · 中文 README

**在安卓手机上本地运行 Pi 编码 agent 的侧载客户端**

Tau 将官方 Pi 编码 agent 及其运行时（Node 26、bash/git/curl/jq/Python/ffmpeg 等）打包进 Android 应用，运行时、文件、会话与密钥全部留在设备本地，工具调用在手机上真实执行。提供 WebView 聊天界面、工具调用确认卡、最多 5 个并行会话与子代理模式、本地文件工作区、真实 bash 终端、MCP 服务器管理、SKILL.md 技能面板与用量预算控制。分发方式为 GitHub Releases 的 arm64-v8a 调试签名 APK（Android 8+，需侧载，不上架 Google Play）。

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

- 本地运行 Pi agent：运行时、文件、会话、密钥全在设备上，工具调用真实执行
- 工具确认卡片与四级权限等级，子代理仅自动放行只读工具
- 最多 5 个并行会话槽位，切换会话不打断运行中任务
- 内置 Termux aarch64 组件库（必装 55 个 + 可选 171 个），下载源可切换国内镜像

## 适用场景

- 通勤或无电脑场合用手机改代码、查日志、跑脚本
- 把手机当 Linux 小机器写 Python、转码、处理文档
- 多会话并行处理不同编码任务
- 本地处理文件且不上传数据到远程开发机

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Tau 在手机上直接运行官方 Pi 编码 agent。运行时、文件、会话、密钥全部在
> L120: - 多提供商、自定义接口（地址、协议 `openai-completions` / `openai-responses` /
> L218: - **运行时**：Node 26 + Pi 1.9.x + bash/git/curl/jq/rg/fd/Python 3.14/ffmpeg，首次启动解压。

## 星数曲线

```mermaid
xychart-beta
    title "sovoyf999/Tau 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-23 5 → 2026-12-25 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 low · 依据 README sha `4f678e100f90` · [字段定义](../../DATASET.md)*
