# monteslu/romdev

⭐ 54 · JavaScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/monteslu/romdev) · 个人维护

**MCP 工具服务器：让编码代理构建、运行调试复古游戏 ROM**

romdev 是一个工具服务器，通过 MCP 和 HTTP 暴露 38 个工具，供编码代理（或人工、脚本）构建、运行、调试、逆向工程和重新编译复古主机游戏。支持 25 个平台（NES、Game Boy、SNES、Genesis、N64、PS1、PICO-8 等），所有编译器工具链、libretro 模拟器核心与 Rizin/Ghidra 分析引擎以 WebAssembly 形式经 npm 分发，无需额外安装。功能覆盖素材转换、内存检查、字节级反汇编重组装、静态重编译到 wasmcart、基于 splat 的匹配反编译，以及 SDL 窗口人工试玩。Node 24+，跨 Linux/Windows/macOS。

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

- 38 个工具经 MCP 与 HTTP 暴露，覆盖构建/运行/逆向/反编译
- 25 个平台，工具链与模拟器核心全部以 WebAssembly 经 npm 分发
- 静态重编译整卡 ROM 为 wasmcart，并逐帧与参考核心比对
- decomp 工具驱动 N64/PS1 匹配反编译项目（m2c + 原版编译器 + permuter）

## 适用场景

- 让编码代理 fork 示例游戏并一键构建、运行、截图
- 对已有 ROM 做内存搜索、断点调试与反汇编修改（romhack）
- 把经典主机 ROM 静态重编译为 WebAssembly cart
- 在无 Python/make 的环境下做 N64/PS1 匹配反编译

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
    x-axis ["2026-11-26", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-18"]
    y-axis "stars" 51 --> 57
    line [52, 53, 55, 56, 54, 54]
```

2026-11-26 52 → 2026-12-18 54（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `20b8fac271f1` · [字段定义](../../DATASET.md)*
