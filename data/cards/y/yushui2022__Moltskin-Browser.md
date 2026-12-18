# yushui2022/Moltskin-Browser

⭐ 100 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/yushui2022/Moltskin-Browser) · [官网](https://github.com/yushui2022/Moltskin-Browser/releases) · 个人维护 · 中文 README

**面向多账号管理与 AI Agent 的开源反指纹浏览器**

基于对 Chromium 159 打 10 个 C++ 补丁构建的反检测指纹浏览器：每个配置文件有独立硬件/Canvas/WebGL/WebRTC 指纹、独立 cookies 与独立代理，可作为桌面多账号浏览器，也可经 MCP（63 工具）与 CDP 作为 Claude Code、Codex、Cursor、Playwright、browser-use 的隐身 Chromium 后端。支持批量导入（Excel/CSV/JSON/AdsPower/BitBrowser）、每配置文件加密凭据存储与代理。MIT 许可，提供 macOS/Windows/Linux 桌面安装包与源码安装；PyPI 独立包当前暂停在 1.0.4。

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

- 10 个 C++ 补丁修改 Chromium 159 内核实现指纹管理
- 内置 63 工具 MCP 服务器与 moltskin-browser CLI，支持 CDP 接入 Playwright/browser-use
- 每配置文件独立指纹、cookies、代理与加密凭据存储
- 批量导入含 AdsPower/BitBrowser 迁移与 external_id 幂等重试

## 适用场景

- 多账号隔离管理，每配置文件独立指纹与代理
- 让 Claude Code/Codex/Cursor 经 MCP 使用配置文件隔离的隐身浏览器
- 用 Playwright 或 browser-use 通过 CDP 接入本地隐身 Chromium
- 从 AdsPower/BitBrowser 批量迁移配置文件数据

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L25: **Moltskin** is an open-source **anti-detect fingerprint browser** built on 10 orthogonal C++ patches for Chromium 
> L75: - **Claude Code / Codex / Cursor via MCP** *(isolated cookies, per-profile proxy & zero-`Runtime.enable` page contr

## 星数曲线

```mermaid
xychart-beta
    title "yushui2022/Moltskin-Browser 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 14 --> 92
    line [20, 21, 22, 23, 24, 37, 50, 62, 64, 77, 79, 86]
```

2026-12-04 20 → 2026-12-18 86（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `fdb4db72c1a1` · [字段定义](../../DATASET.md)*
