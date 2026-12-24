# citrusli2026/dsh-desktop

⭐ 33 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/citrusli2026/dsh-desktop) · [官网](https://dsh-desktop.com) · 个人维护 · 中文 README

**给 DeepSeek Harness 官方 WebUI 提供开箱即用的 Electron 桌面外壳**

社区维护的 Electron 桌面壳，将官方 @deepseek-ai/dsh WebUI 打包为桌面应用：内置固定版 Node.js 24 运行时与完整依赖闭包，免除手动安装 Node 与终端启动。提供原生窗口与托盘、全局唤起快捷键、崩溃自动重启、插件安全模式隔离、一键健康检查、会话回收站、预设导入导出，Windows 支持原地自动更新，macOS/Linux 提供安装包。与 CLI 可共存，独立数据目录存放设置与 API key。MIT 许可，与 DeepSeek AI 无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置固定版 Node.js 24 运行时，无需自行安装环境
- 崩溃自动重启、错误页重试与插件安全模式隔离
- 一键健康检查与可导出的脱敏诊断报告
- Windows 原地自动更新，安装包提供 .sha256 校验

## 适用场景

- 想在桌面直接使用 DeepSeek Harness WebUI 而不折腾 Node 环境
- 管理第三方插件并在其损坏时快速恢复
- 多台设备间分享 Agent 预设配置

## 场景标签

 · 领域:LLM 基础设施/桌面工具

## 证据(README 行号)

> L5: A dependable Electron desktop shell for DeepSeek Harness (`dsh`): the official WebUI, packaged for your desktop — do
> L27: `dsh-desktop` is a community-maintained personal project focused on a reliable Electron shell plus an out-of-the-bo

## 星数曲线

```mermaid
xychart-beta
    title "citrusli2026/dsh-desktop 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 22 --> 34
    line [23, 24, 25, 26, 27, 28, 29, 31, 33, 33]
```

2026-11-25 23 → 2026-12-24 33（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `0460f876b43e` · [字段定义](../../DATASET.md)*
