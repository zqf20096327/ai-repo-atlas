# tomlin7/Morsel

⭐ 263 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/tomlin7/Morsel) · [官网](https://morsel.tomlin7.com) · 个人维护

**面向开发者的多平台开源代码编辑器（前身为 Biscuit）**

Morsel 是一个以 monorepo 形式组织的代码编辑器项目：主桌面编辑器基于 Tauri 2 (Rust) + React 19 + Monaco，另含基于 Rust + GPUI 的 GPU 加速原生编辑器、Next.js 文档站点，以及 Python + Tkinter 的 Biscuit v1 遗留版本。官方在每次 tagged release 生成 Windows (.exe/.msi)、macOS (.dmg)、Linux (.AppImage/.deb) 多平台二进制，也可通过 Bun + Rust 工具链从源码构建。仓库主题标签包含 ai、copilot、cursor、lsp 等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双编辑器实现：Tauri 2 (Rust)+React 19+Monaco 与 Rust+GPUI GPU 加速原生编辑器
- 每次 tagged release 生成 Windows/macOS/Linux 多平台官方二进制
- 含 Biscuit v1 遗留版本（Python + Tkinter，2000+ commits）
- 主题标签含 ai、copilot、cursor、lsp

## 适用场景

- 在 Windows/macOS/Linux 桌面环境使用开源代码编辑器
- 从源码构建并参与编辑器开发贡献

## 场景标签

 · 领域:开发者工具/代码编辑器

## 证据(README 行号)

> L3: A code editor that respects your taste *(previously known as Biscuit).*
> L30: |`tauri/`|Primary desktop code editor|Tauri 2 (Rust) + React 19 + Monaco|
> L31: |`gpui/`|GPU-accelerated native code editor|Rust + GPUI|

## 星数曲线

```mermaid
xychart-beta
    title "tomlin7/Morsel 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 262 --> 266
    line [265, 263, 264, 263, 263]
```

2026-11-30 265 → 2026-12-11 263（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `ffdacd698a26` · [字段定义](../../DATASET.md)*
