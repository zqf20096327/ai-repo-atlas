# dilluti0n/sib

⭐ 11 · Shell · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/dilluti0n/sib) · [官网](https://git.dilluti0n.com/sib.git/) · 个人维护

**基于 Git 构建的 AI 命令行客户端**

Sib 是构建在 Git 之上的 AI 客户端：用户通过 `sib ask` 等命令向模型提问，回复以可编辑形式呈现；支持通过 bash 运行命令，任意可执行文件可注册为工具（默认开启 bash 工具免确认，可关闭）。提供 `sibwebd` Web UI。安装需 bash、git、jq、curl，并用 Go 从源码构建，之后连接订阅或 API key。文档含 Setup、教程、技巧与链命名规范。个人开发，GPLv3 only 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Git 的 AI 客户端，命令行提问并编辑模型回复
- 任意可执行文件可注册为工具，bash 默认可用
- 附带 Web UI（sibwebd）
- GPLv3 only 许可，源码构建安装

## 适用场景

- 在终端里向模型提问并把回复保存为可追踪的记录
- 让模型通过 bash 命令操作 Linux 环境
- 通过 Web UI 在日常工作中与模型交互

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: An AI client built on Git.
> L16: Sib can run bash commands too. [Any executable can be a

## 星数曲线

```mermaid
xychart-beta
    title "dilluti0n/sib 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-28 11 → 2026-12-31 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f7fb93489c58` · [字段定义](../../DATASET.md)*
