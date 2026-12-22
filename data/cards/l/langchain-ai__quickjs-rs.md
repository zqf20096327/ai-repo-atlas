# langchain-ai/quickjs-rs

⭐ 18 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/langchain-ai/quickjs-rs) · 组织维护

**让 Python 在沙箱中安全运行 LLM 生成 JS 脚本的库**

在 Python 进程内通过沙箱运行 JavaScript 的库，定位的场景是语言模型生成短脚本并调用宿主提供的函数：每个脚本在几毫秒内启动的独立 QuickJS VM（quickjs-ng 编译为 WebAssembly，由 wasmtime 运行）中执行，无文件系统、网络与浏览器 API，只能访问显式注册的 Python 宿主函数，带默认 64 MiB 内存上限与 5 秒超时，支持 async 宿主函数、TypeScript 类型剥离、上下文快照与恢复。以纯 Python wheel 分发，运行时唯一依赖为 wasmtime。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 进程内 WebAssembly 沙箱，每个 context 独立 wasm 实例隔离
- 毫秒级启动新 VM，带 64 MiB 内存上限与 5 秒 eval 超时
- 宿主函数为普通 Python 函数，支持 sync/async 与 Promise
- 支持上下文快照/恢复与 .ts/.tsx 类型剥离

## 适用场景

- 让语言模型生成的脚本在受限沙箱中调用你提供的函数
- 为不可信脚本设置内存与执行时间上限防止死循环
- 在同一 Python 进程内隔离运行多段 JavaScript 代码

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: quickjs-rs runs JavaScript from Python, inside a sandbox, in the same process.
> L10: It exists for one job: a language model writes a short script that calls functions you provide, and you run it.

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/quickjs-rs 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-30", "2026-12-15", "2026-12-18", "2026-12-22"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-11-23 15 → 2026-12-22 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `29d80f6369b0` · [字段定义](../../DATASET.md)*
