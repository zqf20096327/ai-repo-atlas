# altafino/crazy

⭐ 19 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/altafino/crazy) · [官网](https://github.com/altafino/crazy#readme) · 个人维护

**Linux 桌面工作台：描述应用后由 AI 编码代理构建、预览并安装**

本地优先的桌面应用，把“描述→规划→审批→预览→提交→构建→安装”的代理开发闭环整合进一个窗口：通过适配器接入编码代理（首个为 Claude Code，经 stream-json 协议驱动并实时弹权限卡），每次运行有 diff 与回滚，内置真实 Git 与 GitHub 操作，可构建 AppImage/deb/rpm/Windows 安装包并装入 GNOME 启动器。仅支持 Linux（Manjaro+GNOME 上日常开发），非云服务、非无代码工具，凭据由 Claude Code 与 GitHub CLI 各自管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 每个编辑与命令以审批卡呈现，默认 Allow once，风险操作（sudo/git push 等）强制询问
- 每次运行生成 diff、可勾选回滚，运行前记录 Git 检查点
- 一键构建 AppImage 并安装到 GNOME 启动器，支持激活/回滚版本
- Environment Doctor 检查全部依赖工具并给出修复指引

## 适用场景

- 用自然语言描述让代理逐步搭出一个小工具并装进系统
- 审批并审查代理的每次文件改动，出错即回滚
- 为自己的应用生成可分发的 AppImage/deb/rpm 包

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A local-first desktop workbench for creating, building, versioning and installing your own apps with AI coding agent
> L71: Under the hood Studio is a Tauri 2 app: a Rust backend that runs the agent, Git, builds and installs, and a Vue 3 f

## 星数曲线

```mermaid
xychart-beta
    title "altafino/crazy 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-17", "2026-12-23"]
    y-axis "stars" 11 --> 20
    line [12, 13, 14, 13, 16, 18, 19, 19]
```

2026-11-24 12 → 2026-12-23 19（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `23a3264f7307` · [字段定义](../../DATASET.md)*
