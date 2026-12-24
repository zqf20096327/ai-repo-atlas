# yushui2022/Moltskin-Browser

⭐ 309 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/yushui2022/Moltskin-Browser) · [官网](https://github.com/yushui2022/Moltskin-Browser/releases) · 个人维护 · 中文 README

**基于魔改 Chromium 的反检测指纹浏览器，隔离环境供 AI 代理使用**

Moltskin 是在 Chromium 159 上施加 10 个 C++ 补丁构建的开源反检测指纹浏览器（MIT）。每个配置文件在物理隔离环境中运行，拥有独立硬件/Canvas/WebGL/WebRTC 指纹、独立 cookie 与代理，内置 11,474 条相干硬件指纹池与 300+ 系统字体模拟。可作为桌面多账号浏览器使用，也可通过内置 64 工具 MCP 服务器、moltskin-browser CLI 或 3 行 CDP 接入，供 Claude Code、Codex、Cursor、Playwright、browser-use 等代理调用。提供 macOS/Windows/Linux 桌面安装包，支持 Excel/CSV/JSON/AdsPower/BitBrowser 批量迁移。项目自述处于 Beta 阶段，尚未经第三方安全审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 Chromium 159 的 10 个 C++ 内核级反检测补丁
- 每配置文件独立指纹、cookie 与代理的物理隔离
- 内置零 Runtime.enable 的 64 工具 MCP 服务器与 CDP 接入
- 11,474 条双系统相干硬件指纹池（无放回采样）

## 适用场景

- 多账号/多区域店铺管理与代理客户工作区隔离
- 让 Claude Code 等 AI 代理通过隔离浏览器执行自动化任务
- 本地化 QA 与隐私隔离测试
- 从 AdsPower/BitBrowser 批量迁移账号配置

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L25: **Moltskin** is an open-source **anti-detect fingerprint browser** built on 10 orthogonal C++ patches for Chromium 
> L58: > **Project Stage, Intended Use & Built-In Safeguards (`Beta`)**: Moltskin is designed for **authorized multi-regio
> L60: ## MCP & CDP for AI Agents & Developers

## 星数曲线

```mermaid
xychart-beta
    title "yushui2022/Moltskin-Browser 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 337
    line [20, 21, 22, 23, 24, 37, 50, 62, 64, 77, 79, 86, 100, 226, 244, 260, 270, 309]
```

2026-12-04 20 → 2026-12-24 309（+289）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `1e8f10ec2a5f` · [字段定义](../../DATASET.md)*
