# rtk-ai/rtk

⭐ 91,052 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/rtk-ai/rtk) · [官网](https://www.rtk-ai.app) · 组织维护

**为 AI 编码代理压缩命令输出以降低 token 消耗的 CLI 代理**

用 Rust 编写的命令行代理，通过 hook 接入 AI 编码工具，拦截并压缩命令输出（测试、diff、日志、构建），使代理读取的输出减少 60-90%，覆盖 Git、Cargo、npm、pytest、Docker 等 100+ 命令，每条命令耗时低于 25ms。提供 rtk gain 统计节省量、rtk bypass 获取未过滤输出、可选 pipeline 文件扩展到大文件读取与 API 流量清理、可选 rtk-proxy 守护进程处理 provider API 流量。单二进制、无依赖，支持 18 个编码工具的 hook/plugin/rules 安装；另有面向企业的 RTK Pro 商业控制层与 BUSL-1.1 许可的独立代理组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.8 天,年发版 100,172 位贡献者
- 涨星:近 1 天 **+159**(自 20261016 起算)
- 平台:WINDOWS / MACOS / LINUX · 协议:—

## 能力要点

- 通过 hook 拦截命令输出并压缩，100+ 命令覆盖，每条低于 25ms
- rtk gain 在本机统计 token 节省量，rtk bypass 运行未过滤命令
- 可选 pipeline 文件：压缩工具输出、将大文件交给更便宜模型、清理 API 流量
- rtk init -g 为 18 个 AI 编码工具一键安装 hook/plugin/rules

## 适用场景

- 让 Claude Code 等编码代理读取更少的命令输出以降低 token 成本
- 在测试、diff、构建输出过大时保留失败信息并压缩通过项
- 公司层面集中管理多个 AI agent 的调用、预算与审计

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: RTK — Rust Token Killer. Fewer tokens, more possibilities.
> L3:  The cost reduction engine for AI coding agents.
> L188: RTK supports 18 AI coding tools. With a **hook** or **plugin**, `rtk init` installs it and compression is automati

## 星数曲线

```mermaid
xychart-beta
    title "rtk-ai/rtk 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 87512 --> 91373
    line [87833, 87945, 88044, 88107, 88207, 88355, 88511, 88667, 88803, 88881, 88969, 89071, 89327, 89466, 89608, 89720, 89806, 89932, 90033, 90186, 90285, 90388, 90480, 90626, 90786, 90924, 91052]
```

2026-11-26 87,833 → 2026-12-25 91,052（+3,219）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `4a549d643f23` · [字段定义](../../DATASET.md)*
