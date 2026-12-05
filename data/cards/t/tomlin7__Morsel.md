# tomlin7/Morsel

⭐ 263 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/tomlin7/Morsel) · [官网](https://morsel.tomlin7.com) · 个人维护

**面向开发者的开源桌面代码编辑器（前身为 Biscuit）**

Morsel（前称 Biscuit）是一个以 monorepo 形式组织的代码编辑器项目：主桌面编辑器基于 Tauri 2 (Rust) + React 19 + Monaco，另含 GPU 加速编辑器包 GPUIX、Next.js 文档站点，以及 Python + Tkinter 编写的 Biscuit v1 遗留版本。官方在每次 tagged release 生成 Windows (.exe/.msi)、macOS (.dmg，含 Apple Silicon 与 Intel universal binary)、Linux (.AppImage/.deb) 多平台二进制；从源码构建需要 Bun 与 Rust stable 工具链。仓库主题标签含 agents、copilot、ai、lsp、debugger、extensions。MIT 许可。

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

- Tauri 2 (Rust) + React 19 + Monaco 桌面编辑器主包
- 每次 tagged release 生成 Windows/macOS/Linux 多平台安装包
- 包含 GPU 加速编辑器包 GPUIX 与 Biscuit v1 遗留代码
- 支持源码构建（Bun + Rust 工具链）

## 适用场景

- 下载多平台安装包作为桌面代码编辑器使用
- 从源码克隆并构建参与编辑器开发
- 查看 Biscuit v1 遗留版本代码

## 场景标签

 · 领域:开发者工具/编辑器

## 证据(README 行号)

> L30: |`tauri/`|Primary desktop code editor|Tauri 2 (Rust) + React 19 + Monaco|
> L41: |**Windows**|`.exe` / `.msi`|64-bit standalone installer and MSI package|

## 星数曲线

```mermaid
xychart-beta
    title "tomlin7/Morsel 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-05"]
    y-axis "stars" 262 --> 266
    line [265, 263]
```

2026-11-30 265 → 2026-12-05 263（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `d798bf6dafd6` · [字段定义](../../DATASET.md)*
