# aliasfoxkde/FireCraft

⭐ 48 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/aliasfoxkde/FireCraft) · [官网](https://aliasfoxkde.github.io/FireCraft/) · 个人维护

**纯 Rust 重写的开源位图/矢量/Web 图形编辑器**

以 clean-room 方式独立实现的 Adobe Fireworks 风格图形编辑器，用 Rust 编写，Windows 与 Linux 原生运行，也可通过 WebAssembly + PWA 在浏览器中运行。功能覆盖矢量与位图混合编辑、图层、文本、符号、动画补间、SVG/PSD 等多格式导入导出，以及原生 .fw.png 文件读写。通过共享命令注册表同时驱动 GUI、headless CLI、MCP JSON-RPC 服务器与 SDK，并提供可选扩展（Intelligence、Notebook、Terminal、Debug）。提供发布下载包、网页版与源码构建路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 矢量+位图混合编辑，含贝塞尔、布尔运算与非破坏性 Live Effects
- 原生 .fw.png 读写（mkTS/mkBT 树与未知块保留）
- 同一命令注册表驱动 GUI、headless CLI、MCP 服务器与 SDK
- Windows/Linux 原生与 WebAssembly + PWA 浏览器运行

## 适用场景

- 在 Windows/Linux 或浏览器中做矢量与位图设计
- 读写 Adobe Fireworks 的 .fw.png 工程文件
- 通过 CLI 脚本或 MCP 服务器自动化图形处理任务

## 场景标签

 · 领域:图形设计/桌面与 Web 工具

## 证据(README 行号)

> L3:  Open-Source Raster, Vector &amp; Web Graphics Editor
> L43:  Scriptable &amp; Opt-In
> L91: - **Import / Export:** PNG, JPEG, GIF (static/animated), BMP, TIFF, WebP, WBMP, SVG (two-pass `<defs>` gradients, i

## 星数曲线

```mermaid
xychart-beta
    title "aliasfoxkde/FireCraft 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 28 --> 49
    line [29, 31, 32, 33, 35, 38, 40, 41, 42, 41, 44, 45, 46, 47, 48, 48]
```

2026-11-25 29 → 2026-12-24 48（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bb6492b4fead` · [字段定义](../../DATASET.md)*
