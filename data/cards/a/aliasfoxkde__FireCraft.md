# aliasfoxkde/FireCraft

⭐ 35 · Rust · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/aliasfoxkde/FireCraft) · [官网](https://aliasfoxkde.github.io/FireCraft/) · 个人维护

**开源 Rust 图形编辑器：复刻 Fireworks 矢量+位图工作流**

以 Rust 编写的矢量与位图混合图形编辑器，围绕共享文档引擎与命令注册表组织，覆盖桌面应用、WebAssembly 构建、CLI、脚本宿主与 MCP 服务器多种前端。支持 Fireworks PNG 原生格式读写、PNG/JPEG/SVG/PSD 等多格式导入导出、路径编辑、位图修饰、文本与符号系统。提供 GitHub 发布二进制（DEB/AppImage/Flatpak 等）与 Web 版，亦可从源码构建；文档注明尚未达到全部 Fireworks CS6 工作流的功能完备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 同一引擎驱动桌面、WebAssembly、CLI、脚本与 MCP 多种前端
- Fireworks PNG（.fw.png）格式读写并保留未知文档节点
- 257 个注册命令，CS6 DOM 对齐矩阵 268 项已承接
- 动画 GIF 导入导出与面向 Web 的导出工作流

## 适用场景

- 在 Linux/macOS/Windows 上进行矢量与位图混合编辑
- 读写与转换 Fireworks PNG 格式的历史设计文件
- 通过 CLI 或脚本批量检查与转换图形文档

## 场景标签

 · 领域:设计/图形编辑工具

## 证据(README 行号)

> L22: FireCraft is an independent, clean-room reimplementation of the hybrid vector-and-bitmap graphics editor workflow a
> L24: The goal is not to reproduce Adobe's code or redistribute its assets. The goal is to preserve the productive Firewo
> L45: - **Automation:** a shared command registry, journal/replay, ExtendScript-compatible `.jsf` execution, headless CLI

## 星数曲线

```mermaid
xychart-beta
    title "aliasfoxkde/FireCraft 星数(近 13 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-04", "2026-12-08"]
    y-axis "stars" 19 --> 34
    line [20, 22, 23, 24, 25, 26, 27, 28, 29, 31, 32, 33, 33]
```

2026-11-08 20 → 2026-12-08 33（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4f70753d7fd7` · [字段定义](../../DATASET.md)*
