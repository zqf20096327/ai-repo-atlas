# Pi-in-Go/PiG

⭐ 962 · Go · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Pi-in-Go/PiG) · [官网](https://pi-in-go.dev) · 个人维护

**Pi 终端编码 agent 的 Go 原生单二进制移植版**

将 TypeScript 实现的 Pi 编码 agent 忠实移植为 Go 单一二进制，无需 Node.js 运行时，以钉定的上游 Pi 1.9.0 行为为兼容契约，配对奇偶性场景验证移植进度。终端中运行 agent loop，通过 /login 连接订阅或设置 API key；TypeScript 扩展经兼容运行时模块执行，另支持 Go/Rust/Python/Common Lisp 编写扩展，并可打包为可分享的 Piglet 可执行文件。提供 RPC 模式在 Unix socket 上服务多会话；0.x 预稳定阶段，Windows 支持为预览，且非 Pi 官方发布。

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

- 单二进制 Go 实现，无 Node.js 依赖，TypeScript 扩展经兼容运行时继续可用
- 多语言扩展 SDK（Go/Rust/Python/Common Lisp）与可打包的 Piglet 独立可执行组合
- RPC 模式在 Unix socket 上每连接一个会话（0600 权限，无认证）
- 钉定上游 Pi 1.9.0 为行为基准，配对奇偶性场景与移植台账

## 适用场景

- 在终端中运行与 Pi 行为一致的编码 agent
- 为 agent 编写 Go/Rust/Python 扩展并打包成独立 Piglet 分发
- 通过 Unix socket RPC 服务多个并行 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: PiG is Pi, the minimal and extensible coding agent for the terminal, rebuilt in Go as one native binary with no Nod
> L65: Start PiG in the directory where you want it to work, run `/login` to connect a subscription or set your provider's

## 星数曲线

```mermaid
xychart-beta
    title "Pi-in-Go/PiG 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 938 --> 964
    line [940, 943, 949, 959, 962]
```

2026-12-07 940 → 2026-12-13 962（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `c14a178705ad` · [字段定义](../../DATASET.md)*
