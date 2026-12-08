# WSL043/DSH-Portable

⭐ 117 · JavaScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/WSL043/DSH-Portable) · [官网](https://wsl043.github.io/DSH-Portable/) · 个人维护 · 中文 README

**DeepSeek Harness 桌面端的便携版发行：会话与数据随文件夹迁移**

将 DeepSeek Harness（AI 桌面应用）打包为便携版发行：应用、会话、设置、插件与工作区保存在同一文件夹，可拷贝到 U 盘或同系统同架构的另一台电脑继续使用。0.x 稳定版覆盖 Windows/macOS/Linux，支持核心版本选择（最多 5 个已验证版本）、在线/离线更新、修复与回滚；1.x 候选版封装官方 Windows 桌面端，按小时校验官方更新源并在签名、SHA-512 等检查通过后发布。为独立社区项目，非 DeepSeek 官方，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 0.x 支持 Windows x64、macOS（arm64/x64）、Linux（AppImage/完整便携文件夹）
- 数据与设置集中于便携文件夹，跨机迁移以拷贝文件夹方式完成
- 0.x 更新支持核心版本独立选择、离线更新（JSON+sig+ZIP）与修复工具
- 1.x 版每小时检查官方更新源，经签名与 SHA-512 校验后发布渠道

## 适用场景

- 在无安装权限的电脑上从 U 盘直接运行 DeepSeek Harness
- 在多台电脑之间迁移会话、插件与工作区
- Windows 离线环境下部署（完整离线 ZIP 含 WebView2）

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7:  Portable DeepSeek Harness: copy one folder to a USB drive and keep working on another computer.
> L32: - **For portable use:** Download DSH-Portable to keep your app and data in one folder, carry it on a USB drive, or 

## 星数曲线

```mermaid
xychart-beta
    title "WSL043/DSH-Portable 星数(近 17 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 93 --> 119
    line [95, 97, 98, 99, 100, 101, 102, 103, 104, 105, 106, 108, 113, 114, 116, 117, 117]
```

2026-11-08 95 → 2026-12-08 117（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `8bef193e4d9d` · [字段定义](../../DATASET.md)*
