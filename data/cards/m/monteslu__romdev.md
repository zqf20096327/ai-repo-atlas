# monteslu/romdev

⭐ 56 · JavaScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/monteslu/romdev) · 个人维护

**给编码 agent 与开发者的复古游戏 ROM 制作/逆向 MCP 工具服务器**

romdev 是一个通过 MCP 和 HTTP 暴露 38 个工具的服务器，让编码 agent 或人工用户构建、运行、调试、逆向工程并重编译复古主机游戏，覆盖 28 个平台（含 PICO-8、wasmcart、jsgame）。所有编译器、模拟器核心与分析引擎以 WebAssembly 形式经 npm 分发，无需额外安装；支持 NES/SFC/GB 等标准 ROM 输出、内存检查、反编译、静态重编译，以及 SDL 窗口人工试玩。要求 Node 24 以上，Linux/Windows/macOS 通用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 38 个 MCP/HTTP 工具：构建、资产编码、模拟器逐帧检查、断点调试、反编译
- Rizin/Ghidra 编译为 WebAssembly，提供 18 平台的函数检测与 C 伪代码
- 支持 NES/Genesis/GB 等整 ROM 静态重编译为 wasmcart 并逐帧校验
- 工具链/核心全部为 WebAssembly，npx 一条命令启动，无其他依赖

## 适用场景

- 让编码 agent 帮我从一个示例游戏 fork 并构建 GB/PICO-8 homebrew
- 对老卡带做内存搜索、断点与字节级可重建反汇编的逆向分析
- 把现有 NES/Genesis ROM 重编译成 wasmcart 并逐帧验证一致性
- 边跑游戏边截帧、检查闪烁和逐帧耗时

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: romdev is a tool server that lets a coding agent (or you) build, run, debug, reverse-engineer and recompile retro co
> L17: romdev exposes 38 tools over MCP and plain HTTP. Each tool is a verb with an operation axis, such as `memory({op:'s
> L37: The tools work just as well called by hand or from scripts.

## 星数曲线

```mermaid
xychart-beta
    title "monteslu/romdev 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-19"]
    y-axis "stars" 51 --> 57
    line [52, 53, 55, 56, 54, 54]
```

2026-11-26 52 → 2026-12-19 54（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c17d0a0f620f` · [字段定义](../../DATASET.md)*
