# Jimmo910/naparnik-agent

⭐ 4 · Rust · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/Jimmo910/naparnik-agent) · 个人维护

**跨平台终端 AI 编码代理，1С:Напарник 服务的独立 CLI 客户端**

用 Rust 编写的终端代理程序，运行于 Windows、Linux 与 macOS，通过用户自有的 API 密钥连接 1С:Напарник 公共服务（code.1c.ai）。用户在项目目录输入任务，代理执行代码编辑与命令，提供 ask/auto-edit/plan/full-auto 四种权限模式、命令沙箱（Linux/macOS 经 bubblewrap）、会话保存与续接、MCP 服务器支持及 naparnik doctor 自检。README 声明其为独立项目，与 1С 公司无隶属关系。提供各平台预编译安装包与安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种权限模式（ask/auto-edit/plan/full-auto）控制编辑与命令执行
- Linux/macOS 经 bubblewrap 实现命令沙箱隔离
- 会话持久化与 --continue 续接、断流恢复机制
- naparnik doctor 自检密钥、服务器连接、限额与沙箱状态

## 适用场景

- 在终端用自然语言驱动代理完成 1C/BSL 项目的代码任务
- 团队员工使用自有 1С:Напарник API 密钥接入编码代理
- 需要对模型执行的命令做沙箱隔离的本地开发流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Агент в терминале для Windows, Linux и macOS. Rust.
> L5: Программа работает через публичный API сервиса 1С:Напарник (code.1c.ai) с вашим собственным ключом. Это
> L88: **4. Работа.** В каталоге проекта (не в домашнем каталоге) выполните `naparnik`, напишите задачу,

## 星数曲线

```mermaid
xychart-beta
    title "Jimmo910/naparnik-agent 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-25 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 low · 依据 README sha `1fb84eb08277` · [字段定义](../../DATASET.md)*
