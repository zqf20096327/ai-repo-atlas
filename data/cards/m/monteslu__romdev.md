# monteslu/romdev

⭐ 58 · JavaScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/monteslu/romdev) · [官网](https://romdev.org) · 个人维护

**让编码 Agent 构建、运行、调试复古主机游戏工具的 MCP 服务器**

以 MCP 与普通 HTTP 暴露 38 个工具的服务器，供编码 Agent（或人工/脚本）构建、运行、调试、逆向与重编译复古主机游戏，覆盖 PICO-8 在内的 29 个平台及 wasmcart、jsgame 运行时。所有编译器（cc65、SDCC、RGBDS、SGDK 等）、libretro 模拟器核心、Rizin/Ghidra 分析引擎均以 WebAssembly 形式随 npm 分发，无其他安装项；npx 一条命令启动，需 Node 24+，跨 Linux/Windows/macOS 运行。部分平台（DOS、PSP、PS2 等）以按需插件下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP/HTTP 暴露 38 个工具：构建、资源编码、模拟器步进截图、内存读写、断点与反汇编
- 编译器与 libretro 核心、Rizin/Ghidra 全部以 WebAssembly 经 npm 分发，无额外安装
- 静态重编译 NES/SNES/GB/GBA/Genesis 等 ROM 为 wasmcart，并逐帧校验与参考核心的差异
- 支持 splat 式 N64/PS1 匹配反编译工作流（m2c、permuter、全 ROM 字节校验）

## 适用场景

- 让编码 Agent 帮我为一台复古主机写并调试 homebrew 游戏
- 修改现有 ROM（romhack），做内存搜索、断点与字节精确重建反汇编
- 对 N64/PS1 游戏做匹配反编译，逐条指令比对原编译器输出
- 以脚本或人工方式直接调用工具做模拟器步进、截图与逆向分析

## 场景标签

 · 领域:游戏开发/复古游戏工具链

## 证据(README 行号)

> L5: romdev is a tool server that lets a coding agent (or you) build, run, debug, reverse-engineer and recompile retro co
> L43: romdev exposes 38 tools over MCP and plain HTTP. Each tool is a verb with an operation axis, such as `memory({op:'s
> L64: The tools work just as well called by hand or from scripts.

## 星数曲线

```mermaid
xychart-beta
    title "monteslu/romdev 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 51 --> 59
    line [52, 53, 55, 56, 54, 56, 57, 58, 58]
```

2026-11-26 52 → 2026-12-24 58（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f4478bd3fe58` · [字段定义](../../DATASET.md)*
