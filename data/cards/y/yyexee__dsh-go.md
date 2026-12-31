# yyexee/dsh-go

⭐ 559 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/yyexee/dsh-go) · [官网](https://yyexee.github.io/dsh-go/) · 个人维护

**在手机上运行并远程控制电脑上 DeepSeek Harness 会话的客户端**

dsh-go 提供面向移动终端的 DeepSeek Harness 运行方式：以 Go 编译的静态二进制分发，针对智能手机 CLI 容器环境做了低内存占用设计，会话管理可容忍蜂窝网络的间歇性连接，并提供命令快捷方式以简化小屏幕触屏上的提示词发送与输出查看，同时支持远程控制 PC 上的 DSH 会话。通过 git clone 获取后以 python 模块方式运行；README 中未给出桌面安装包或完整文档细节。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Go 编译静态二进制分发，面向手机 CLI 容器环境的低内存占用
- 会话管理容忍间歇性蜂窝网络连接
- 远程控制 PC 上的 DSH 会话
- 命令快捷方式简化触屏提示词发送与输出查看

## 适用场景

- 在手机上运行 DeepSeek harness 工作流
- 远程控制电脑上正在进行的 DSH 会话
- 弱网/蜂窝网络环境下维持会话操作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: **DeepSeek​ Harness in your pocket — runs on your phone, and remote-controls your PC**
> L20: On handheld terminals and portable shell environments, dsh-go delivers a lightweight, Go-compiled distribution tail

## 星数曲线

```mermaid
xychart-beta
    title "yyexee/dsh-go 星数(近 7 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 454 --> 568
    line [463, 481, 485, 551, 552, 559, 559]
```

2026-12-23 463 → 2026-12-31 559（+96）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `d8c682995f70` · [字段定义](../../DATASET.md)*
