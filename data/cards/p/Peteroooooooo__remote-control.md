# Peteroooooooo/remote-control

⭐ 732 · Rust · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Peteroooooooo/remote-control) · 个人维护 · 中文 README

**免账号跨平台远程桌面与终端工具，支持 AI Agent 远程操控电脑**

基于 Rust 与 iroh 的免账号远程控制工具，覆盖 Windows/macOS/Linux 桌面互控及 Android/iOS 主控，提供最高 144 fps/4K 画面传输、双向文件传输、隐私屏、虚拟屏、Xbox 手柄直通等。网络层面基于 QUIC 抗丢包，直连失败时可经 EasyTier 组网或自建 rc-relay 中转。AI 相关功能为：安装 Skill 后 Claude Code/Codex 可通过 CLI 远程截屏、识别界面元素并点击输入，或执行远程命令与传文件；管理员操作需显式加 --admin 并记录本地日志。AGPL-3.0 许可，Windows 提供 24 MB 单文件 exe，Linux 提供 .deb 与 headless 变体。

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

- 跨平台互控：最高 4K/144 fps/4:4:4，支持隐私屏、虚拟屏与跨屏拉窗
- AI 集成：安装 Skill 后 Claude Code/Codex 可远程操控图形界面与执行命令
- 免账号直连优先，支持自建 rc-relay 中转与多中转自动择优
- 提供 CLI 批量部署与远程运维（deploy.toml、批量码）

## 适用场景

- 手机或另一台电脑远程控制自己的桌面与终端
- 让 Claude Code/Codex 跨电脑操作图形软件或跑命令传文件
- 公司/校园网等受限网络下自建中转实现远程连接
- 批量初始化多台 Windows 被控机器并远程改配置

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8:  开源、免账号的跨平台远程桌面、终端与 AI Agent 控制工具
> L28: - **原生 AI Agent 与命令行**：一键装好 Skill，Claude Code / Codex 就能跨电脑干两件事——**像人一样直接看屏幕点桌面软件**（截屏、识别按钮、点击输入，无需命令行），以及**远程跑命令、传
> L111: ### 4. AI Agent 与 CLI

## 星数曲线

```mermaid
xychart-beta
    title "Peteroooooooo/remote-control 星数(近 12 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 115 --> 788
    line [171, 180, 193, 200, 219, 317, 416, 540, 625, 669, 699, 732]
```

2026-12-10 171 → 2026-12-22 732（+561）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `65b16b447ca4` · [字段定义](../../DATASET.md)*
