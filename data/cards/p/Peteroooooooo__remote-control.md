# Peteroooooooo/remote-control

⭐ 893 · Rust · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/Peteroooooooo/remote-control) · 个人维护 · 中文 README

**免账号跨平台远控工具：桌面互控、终端与 AI Agent 操控**

基于 Rust 与 iroh 的远程控制工具，覆盖 Windows/macOS/Linux 桌面互控与 Android/iOS/HarmonyOS NEXT 主控，提供远程桌面（最高 4K 144fps）、远程终端、双向文件传输、隐私屏、虚拟屏、Xbox 手柄直通与虚拟键鼠。连接基于 QUIC + BBRv3 端到端加密，默认 P2P 直连，内置 EasyTier 组网并支持 Docker 部署自建 rc-relay 中转。免账号，提供安装包下载。AI 部分：一键安装 Skill 使 Claude Code / Codex 能远程看屏并操控桌面 UI 或跑命令；Linux 不支持 AI 图形操控。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Windows/macOS/Linux 三端互控，移动端三平台可作主控
- 原生 AI Agent 集成：Claude Code / Codex 一键装 Skill 后远程操控桌面 UI 与终端
- QUIC+BBRv3 加密直连，内置 EasyTier 组网，支持自建 rc-relay 中转
- 原生 CLI 覆盖截屏、窗口识别、UI 操控、远程执行与传文件

## 适用场景

- 跨平台远程办公与电脑互控，无需注册账号
- 让 AI Agent 代为操作无命令行的图形软件
- 公司/校园网等复杂网络下通过组网或自建中转保持连接
- 多台 Windows 电脑的批量装机与远程运维

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14:  开源、免账号的跨平台远程桌面、终端与 AI Agent 控制工具
> L34: - **原生 AI Agent 与命令行**：一键装好 Skill，让 Claude Code / Codex 直接**像人一样看屏幕操控桌面软件**（Win / macOS），或**远程跑命令、传文件**（三端桌面通用）。
> L127: 主控端打开 **「设置 → AI 集成 → 配置 AI Skills → 安装」**，Claude Code / Codex 就能直接跨电脑干活，主要分两块：

## 星数曲线

```mermaid
xychart-beta
    title "Peteroooooooo/remote-control 星数(近 17 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 99 --> 965
    line [171, 180, 193, 200, 219, 317, 416, 540, 625, 669, 699, 732, 762, 792, 814, 855, 893]
```

2026-12-10 171 → 2026-12-27 893（+722）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f3ad93e34b60` · [字段定义](../../DATASET.md)*
