# aliasfoxkde/FireCraft

⭐ 52 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/aliasfoxkde/FireCraft) · [官网](https://aliasfoxkde.github.io/FireCraft/) · 个人维护

**Rust 编写的开源矢量+位图图形编辑器，致敬 Adobe Fireworks**

以纯 Rust 实现的栅格、矢量与 Web 图形编辑器，运行于 Windows/Linux 原生环境，并可通过 WebAssembly 与 PWA 在浏览器中使用。功能覆盖贝塞尔路径、布尔运算、位图绘制与滤镜、多停止渐变、SVG/PSD 等多格式导入导出、符号与动画状态。原生读写 .fw.png（mkTS/mkBT 树）并保留未知块。共享命令注册表驱动 GUI、headless CLI、MCP JSON-RPC 服务器与可选扩展（Intelligence、Notebook、Terminal、Debug）。提供 Release 安装包、源码构建与 Docker 打包。CS6 完全对齐仍在 issue #289 跟踪。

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

- 矢量+位图混合编辑：Bézier 路径、布尔运算、Live Effects、非破坏性效果
- 原生 .fw.png 读写（mkTS/mkBT 树，未知块保留），SVG/PSD 等多格式导入导出
- 共享命令注册表驱动 GUI、CLI、MCP 服务器与 SDK
- WebAssembly + PWA 形态可在浏览器直接运行，并支持 postMessage 跨应用文件交接

## 适用场景

- 在 Windows/Linux/浏览器中进行矢量与位图混合图形设计
- 读取和继续编辑 Adobe Fireworks 的 .fw.png 工程文件
- 通过 CLI 或 MCP 服务器对图形文档做脚本化批处理
- 导出 SVG、网页 sprite（HTML/CSS）等 Web 图形资产

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3:  Open-Source Raster, Vector &amp; Web Graphics Editor
> L44:  Shared command registry powers the GUI, headless CLI, MCP server, SDK, and opt-in extensions (Intelligence, Notebo

## 星数曲线

```mermaid
xychart-beta
    title "aliasfoxkde/FireCraft 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 30 --> 54
    line [32, 33, 35, 38, 40, 41, 42, 41, 44, 45, 46, 47, 48, 50, 52, 52]
```

2026-12-03 32 → 2027-01-01 52（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `95d30798d10d` · [字段定义](../../DATASET.md)*
