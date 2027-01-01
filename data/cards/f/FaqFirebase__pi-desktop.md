# FaqFirebase/pi-desktop

⭐ 519 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/FaqFirebase/pi-desktop) · [官网](https://pi-desktop.com) · 组织维护 · 中文 README

**Pi/oh-my-pi 编码 agent 的开源桌面 GUI 客户端**

为 Pi 与 oh-my-pi 编码 agent 提供的跨平台桌面图形客户端：在单一窗口内提供流式对话（含工具调用与 diff 展示）、文件树、终端、diff 审查与 Git 操作（提交/推送/PR）、权限模式与自定义允许/拒绝规则、会话与检查点管理、SSH 远程项目运行，以及多工作区和子 agent 监控。通过 RPC 协议驱动 pi 或 omp 引擎，引擎需另行安装或由应用定位。当前处于 alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 Pi 与 oh-my-pi 双引擎，按会话来源自动切换
- 四档权限模式加自定义 allow/deny 规则（含 glob 与 deny 优先）
- 对话内编辑以 diff 呈现，可选回合检查点用于逐文件还原
- SSH 远程运行 agent/终端/Git，本地仅显示窗口

## 适用场景

- 在图形界面里同时管理多个编码 agent 会话与工作区
- 审查并逐文件回滚 agent 对项目的文件修改
- 通过 SSH 在远程 Linux 服务器上运行 agent，本地操作窗口

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A desktop GUI for the Pi and oh-my-pi coding agents. Chat, manage projects, browse files, run commands, and install 
> L69: Pi Desktop speaks Pi's RPC protocol, so it can run either the standard `pi` CLI or the compatible `omp` binary from

## 星数曲线

```mermaid
xychart-beta
    title "FaqFirebase/pi-desktop 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 451 --> 525
    line [457, 460, 462, 465, 466, 469, 474, 476, 480, 483, 486, 487, 488, 489, 491, 493, 496, 501, 503, 505, 507, 509, 511, 515, 519]
```

2026-12-03 457 → 2027-01-01 519（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `97794e835de0` · [字段定义](../../DATASET.md)*
