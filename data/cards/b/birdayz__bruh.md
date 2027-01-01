# birdayz/bruh

⭐ 5 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/birdayz/bruh) · [官网](https://nerden.de/bruh) · 个人维护

**Rust 编写的编码与个人自动化 agent harness，含终端/Web UI**

用 Rust 实现的 agent harness，可运行于终端、浏览器或常驻 daemon。关键机制是 script mode：模型以 TypeScript 模块调用工具（Oxc 去类型、QuickJS 进程内执行），一个模块可批量多次调用，只回传脚本返回内容以保持上下文精简。集成 Bitwarden/Vaultwarden 密码库，凭据以句柄形式传递并需人工批准释放。提供 Firefox 的 WebDriver BiDi 自动化与 WebRTC 实时观看。声明为 pre-release 个人项目，接口与配置可能无预告变更，无稳定性保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- script mode：TypeScript 模块批量调用工具，QuickJS 进程内执行
- Firefox 自动化配合 WebUI WebRTC 实时观看与人工接管
- 密码管理器集成：凭据句柄化、批准后释放、输出筛查
- 终端 UI、管道行模式与内嵌 Web UI，daemon 会话可跨终端附加

## 适用场景

- 在终端里让 agent 修复代码仓库中的 bug
- 通过浏览器自动化完成需要登录的网页操作
- 编写 TypeScript 脚本批量执行个人自动化任务

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: bruh is an agent harness for coding and personal automation, written in Rust. It
> L19: - **Script mode.** With `tools.mode: script` the model's tools are called from a
> L36: - **Crate layout.** The core knows items, providers, tools, events and a session

## 星数曲线

```mermaid
xychart-beta
    title "birdayz/bruh 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-18", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-10 3 → 2027-01-01 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `8b52920eddad` · [字段定义](../../DATASET.md)*
