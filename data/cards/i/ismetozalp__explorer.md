# ismetozalp/explorer

⭐ 10 · JavaScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/ismetozalp/explorer) · 个人维护

**把 Cockpit 网页控制台变成服务器文件管理器的插件**

纯 HTML/CSS/JS 的浏览器端 Cockpit 插件，无构建步骤、无服务端守护进程，特权操作经 Cockpit superuser bridge 执行。功能覆盖多标签/双栏文件浏览、文件名与内容搜索、文本/图片/PDF/音视频预览、Monaco 编辑器、集成终端与 tmux 管理、gh CLI 驱动的 GitHub 面板、自定义 shell 动作、fstab 挂载编辑、SMB/CIFS 与 NFS 网络共享、GRUB 编辑器。面向通过浏览器管理 Linux 服务器的管理员；以源码目录、release zip 或 Makefile 方式安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多标签/双栏文件浏览，支持正则内容搜索与逐文件窗口编辑
- 集成终端与 tmux 会话管理，PTY 走 Cockpit stream channel
- fstab 结构化编辑、SMB/NFS 发现与挂载、GRUB 编辑器
- 经 gh CLI 提供 GitHub 分支、提交浏览器与一键发布

## 适用场景

- 在浏览器中完成服务器文件的上传、编辑与批量操作
- 集中管理 fstab 挂载与 SMB/NFS 网络共享
- 在网页控制台里查看 git 状态并操作 GitHub 仓库

## 场景标签

 · 领域:系统管理/服务器工具

## 证据(README 行号)

> L3: Explorer turns Cockpit's web console into a
> L44: - 🧰 **System tools** — an `/etc/fstab` mounts editor (with SMB/NFS discovery),

## 星数曲线

```mermaid
xychart-beta
    title "ismetozalp/explorer 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-19 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `42ae2617ea96` · [字段定义](../../DATASET.md)*
