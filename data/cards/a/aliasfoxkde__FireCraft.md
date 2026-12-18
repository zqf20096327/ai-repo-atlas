# aliasfoxkde/FireCraft

⭐ 44 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/aliasfoxkde/FireCraft) · [官网](https://aliasfoxkde.github.io/FireCraft/) · 个人维护

**面向设计师的开源 Rust 矢量/位图图形编辑器**

以 Rust 编写的 Adobe Fireworks CS6 净室重实现，提供矢量与位图编辑、网页导出等功能，原生运行于 Windows/Linux/macOS，也可通过 WASM 以 PWA 形式在浏览器运行。采用 17-crate L0–L7 架构，提供 CLI、脚本与 MCP 接口，附快捷键、教程与 CS6 对齐审计文档。需匹配 rust-version 的 Rust 工具链从源码构建，预编译包通过 Release 下载。与 Adobe 无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 净室重实现，原生与 WASM/PWA 双运行形态
- CLI、脚本与 MCP 就绪（MCP Ready）
- 17-crate 分层引擎架构，含 CS6 对齐审计
- 提供 Web 应用、Release 安装包与源码构建三种获取途径

## 适用场景

- 在浏览器或桌面进行矢量与位图图形编辑
- 处理 Fireworks PNG 格式文档
- 通过 CLI/脚本自动化检查与操作图形文档

## 场景标签

 · 领域:图形/创意工具

## 证据(README 行号)

> L3:  Open Source Raster, Vector &amp; Web Graphics Editor
> L24:  <code>rust</code> · <code>egui</code> · <code>wasm</code> · <code>vector-graphics</code> · <code>bitmap-editor</co
> L35: |**Architecture**|Architecture · Toolchains|17-crate L0–L7 engine, `app/` shell, WASM &amp; native packaging|

## 星数曲线

```mermaid
xychart-beta
    title "aliasfoxkde/FireCraft 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 24 --> 45
    line [25, 26, 27, 28, 29, 31, 32, 33, 35, 38, 40, 41, 42, 41, 44]
```

2026-11-19 25 → 2026-12-18 44（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `9939577c4cd1` · [字段定义](../../DATASET.md)*
