# bigduu/Nova

⭐ 27 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/bigduu/Nova) · [官网](https://bigduu.github.io/Pavilion/) · 个人维护 · 中文 README

**Rust 单二进制 MCP 服务器：让 MCP agent 操作真实 macOS/Windows 桌面**

以单个 Rust 二进制提供的 computer-use MCP 服务器，向 Claude Desktop、Cursor、Codex 等 MCP 客户端暴露截图、原生 OCR、键鼠输入、剪贴板、窗口控制与 Accessibility/UIA 操作，支持 stdio 与 HTTP 传输。先读取 AX/UIA 控件树再点击，点击坐标从截图像素空间映射回屏幕；macOS 需屏幕录制与辅助功能权限。附带 nova agent/nova live 命令：经 Bamboo 主机做文本或视觉规划，执行前需终端输入 yes 确认，每个动作重新校验窗口与控件，拒绝过期快照，不自动重试点击。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Rust 二进制，无 Python 运行时，stdio 与 HTTP 传输
- AX/UIA 读取先行，截图像素坐标映射回屏幕
- 完整 Unicode 键盘输入，含中日韩与 emoji
- 每步执行需终端 yes 确认，拒绝过期快照，不自动重试点击

## 适用场景

- 让 MCP agent 在真实桌面应用中截图、点击与输入
- 通过自然语言指令驱动本地窗口内的按钮操作流程
- 在私有数据敏感场景用 --local-only 保持任务与图像在本机

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Let any MCP agent use your real Mac or Windows apps.** Nova is a single Rust
> L6: binary, with no Python runtime, that gives Claude Desktop, Cursor, Codex, Claude
> L8: clipboard access, window/app control and Accessibility/UIA actions on macOS and

## 星数曲线

```mermaid
xychart-beta
    title "bigduu/Nova 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-12-07", "2026-12-16", "2026-12-17", "2026-12-20"]
    y-axis "stars" 24 --> 29
    line [25, 26, 28, 27, 27]
```

2026-11-21 25 → 2026-12-20 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `d37fba275b04` · [字段定义](../../DATASET.md)*
