# yyexee/dsh-go

⭐ 559 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/yyexee/dsh-go) · [官网](https://yyexee.github.io/dsh-go/) · 个人维护

**手机上运行与远程控制 DeepSeek Harness 会话的客户端**

dsh-go 提供 Go 编译的静态二进制分发，面向手持终端与便携 shell 环境，用于在手机 CLI 容器中运行 DeepSeek Harness 工作流，或远程控制 PC 上的 DSH 会话。关键机制包括静态打包以降低内存占用、容忍蜂窝网络间歇连接的会话管理、触屏命令快捷方式简化提示发送与输出查看。安装通过 git clone 获取源码，README 中含自测数据与 Telegram beta 渠道。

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

- Go 编译静态二进制，面向智能手机 CLI 容器打包
- 会话管理容忍间歇性蜂窝网络连接
- 远程控制 PC 上的 DSH 会话
- 触屏快捷命令简化提示发送与输出检查

## 适用场景

- 在手机上随时运行 DeepSeek Harness 工作流
- 外出时远程操控家里电脑上的 DSH 编码会话
- 弱网/移动网络环境下保持 agent 会话不中断

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **DeepSeek​ Harness in your pocket — runs on your phone, and remote-controls your PC**
> L18: On handheld terminals and portable shell environments, dsh-go delivers a lightweight, Go-compiled distribution tail

## 星数曲线

```mermaid
xychart-beta
    title "yyexee/dsh-go 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 454 --> 568
    line [463, 481, 485, 551, 552, 559]
```

2026-12-23 463 → 2026-12-30 559（+96）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `a2bf46044ca1` · [字段定义](../../DATASET.md)*
