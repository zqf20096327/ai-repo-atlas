# monteslu/romdev

⭐ 64 · JavaScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/monteslu/romdev) · [官网](https://romdev.org) · 个人维护

**给编码 Agent 提供复古游戏构建、运行、调试工具的 MCP 服务器**

通过 MCP 与 HTTP 暴露 38 个工具，覆盖复古游戏全流程：WebAssembly 化的各平台工具链（cc65、SDCC、RGBDS 等）、libretro 模拟器核心（截图、输入驱动、内存读写、逐帧验证）、逆向工程（断点、反汇编、静态重编译、N64/PS1 匹配反编译）与资源处理（贴图、音频编码）。所有编译器与分析引擎经 npm 分发，无需额外安装；也可手动或脚本调用同一批工具。需 Node 24 以上，Linux/Windows/macOS 通用。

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

- 38 个工具经 MCP 与 HTTP 暴露，编译器、模拟器核心全以 WebAssembly 经 npm 分发
- 覆盖 28+ 平台的构建与 ROM hacking，输出标准 .nes/.gb/.gba 等格式
- 逐帧验证、重编译比对与反编译匹配等调试分析能力
- playtest() 打开 SDL 窗口支持人工试玩，Agent 同时继续工作

## 适用场景

- 让编码 Agent 帮我从零构建一款 NES 或 Game Boy 复古游戏
- 对老 ROM 做逆向分析与修改，并输出可运行的补丁
- 在多个主机平台之间移植或验证自制游戏

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: romdev is a tool server that lets a coding agent (or you) build, run, debug, reverse-engineer and recompile retro co
> L43: romdev exposes 38 tools over MCP and plain HTTP. Each tool is a verb with an operation axis, such as `memory({op:'s
> L67: The tools work just as well called by hand or from scripts.

## 星数曲线

```mermaid
xychart-beta
    title "monteslu/romdev 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 51 --> 65
    line [52, 53, 55, 56, 54, 56, 57, 58, 61, 63, 64, 64]
```

2026-12-04 52 → 2027-01-02 64（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `5c6d0f783b55` · [字段定义](../../DATASET.md)*
