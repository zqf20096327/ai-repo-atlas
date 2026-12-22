# Pi-in-Go/PiG

⭐ 988 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Pi-in-Go/PiG) · [官网](https://pi-in-go.dev) · 个人维护

**Go 实现的 Pi 终端编程代理：单二进制、免 Node.js**

将 Pi（TypeScript 编写的终端编程代理）按行为契约移植到 Go 的项目，目标是与上游 Pi 1.10.0 保持可观察行为一致，以配对一致性场景做验证。以单个原生二进制分发，无需 Node.js；Pi 的 TypeScript 扩展通过兼容运行时模块执行，另支持用 Go、Rust、Python、Common Lisp 编写扩展，并可将扩展、技能与提示词打包为 Piglet 可执行文件。提供脚本、npm、go install、Nix 等安装方式；当前为 pre-stable 0.x 版本，Windows 支持为预览状态，RPC 服务端套接字无鉴权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 与 Pi 1.10.0 的行为一致性由配对验证场景与端口映射记录保障
- 单原生二进制，无需 Node.js；TypeScript 扩展经兼容运行时模块运行
- 支持 Go/Rust/Python/Common Lisp 多语言扩展，可打包为 Piglet 可执行文件
- RPC 模式在一个 Unix 套接字上按连接提供多个会话（PiG 0.8.0 新增）

## 适用场景

- 在终端用编程代理完成编码任务，且需要免 Node.js 的单二进制运行
- 为 Pi 编写 Go/Rust/Python 扩展或打包独立的 Piglet 组合
- 通过 RPC 套接字同时服务多个代理会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: PiG is Pi, the minimal and extensible coding agent for the terminal, rebuilt in Go as one native binary with no Nod
> L65: Start PiG in the directory where you want it to work, run `/login` to connect a subscription or set your provider's

## 星数曲线

```mermaid
xychart-beta
    title "Pi-in-Go/PiG 星数(近 13 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 936 --> 992
    line [940, 943, 949, 959, 962, 968, 969, 971, 973, 976, 978, 981, 988]
```

2026-12-07 940 → 2026-12-22 988（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `bc3ed0dd9145` · [字段定义](../../DATASET.md)*
