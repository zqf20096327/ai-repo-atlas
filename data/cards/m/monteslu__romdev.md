# monteslu/romdev

⭐ 58 · JavaScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/monteslu/romdev) · [官网](https://romdev.org) · 个人维护

**让编码代理构建、运行、调试复古游戏 ROM 的 MCP 工具服务器**

romdev 是一个工具服务器，通过 MCP 和普通 HTTP 暴露 38 个工具，供编码代理或人工使用：用 WebAssembly 编译的各平台工具链（cc65、SDCC、RGBDS、SGDK 等）构建复古主机游戏，用 libretro WASM 模拟器核心运行、截图、读写内存，并提供逆向工程（断点、反汇编）、静态/匹配反编译（Rizin/Ghidra WASM 版）与性能测量。覆盖 28 个平台。所有组件经 npm 分发，无需额外安装。工具也可由人工或脚本直接调用。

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

- 38 个 MCP/HTTP 工具覆盖构建、运行、逆向、反编译、测量
- 各平台编译器与模拟器核心以 WebAssembly 经 npm 分发
- 支持 28 个平台，含按需插件（DOS/PSP/PS2/NDS/Saturn 等）
- 字节级可重建反汇编与逐帧验证的静态反编译

## 适用场景

- 让编码代理帮我从零开发 Game Boy 或 NES 家brew游戏
- 修改现有 ROM 并重新注入压缩资源
- 对老游戏做反编译与逐帧差异定位
- 在终端上用 SDL 窗口试玩代理正在构建的游戏

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: romdev is a tool server that lets a coding agent (or you) build, run, debug, reverse-engineer and recompile retro co
> L41: romdev exposes 38 tools over MCP and plain HTTP. Each tool is a verb with an operation axis, such as `memory({op:'s
> L61: The tools work just as well called by hand or from scripts.

## 星数曲线

```mermaid
xychart-beta
    title "monteslu/romdev 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 51 --> 59
    line [52, 53, 55, 56, 54, 56, 57, 58]
```

2026-11-26 52 → 2026-12-23 58（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c93dd6351efc` · [字段定义](../../DATASET.md)*
