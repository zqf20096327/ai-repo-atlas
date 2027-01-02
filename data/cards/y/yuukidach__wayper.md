# yuukidach/wayper

⭐ 16 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/yuukidach/wayper) · [官网](https://yuukidach.github.io/wayper/) · 个人维护 · 中文 README

**Wallhaven 壁纸管理器：自动下载、轮换并学习偏好过滤**

面向 Wallhaven 用户的桌面壁纸管理器，提供 GUI（Electron 托盘应用）与 CLI，同一可执行文件支持两者。核心机制：从 Wallhaven 按查询自动下载并按排除标签做服务端与本地过滤；本地训练的偏好模型仅读取元数据（标签/颜色/类别/purity），不读取像素，用 KNN 与全局 sparse+dense 头混合决策，将疑似不需要的下载放入可恢复的 Auto-held 队列；用户通过 Review 视图的 Keep/Dislike 提供训练标签。支持 Hyprland/Sway 多显示器自动方向匹配与收藏/屏蔽/历史管理。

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

- 本地偏好模型仅用 Wallhaven 元数据训练，FastEmbed 语义路径+KNN 检索
- 排除标签同步 Wallhaven 云端黑名单做服务端过滤，减少无效下载
- 键盘驱动的 GUI 与 CLI `--json` 机器可读输出
- 安装包即 CLI：wayper next/status 等命令无需显示服务器即可运行

## 适用场景

- 让壁纸按我的 Keep/Dislike 反馈自动学习过滤偏好
- 在 Hyprland/Sway 多显示器下按屏幕方向自动匹配壁纸
- 通过快捷键或 CLI 快速切换、收藏、屏蔽壁纸

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L4:  The wallpaper manager that learns what you like.
> L152: `wayper model train` learns from local Wallhaven metadata only: normalized tags and
> L178: Open the dedicated **Review** view to teach the model. Choose `Rules`, `Model`, or

## 星数曲线

```mermaid
xychart-beta
    title "yuukidach/wayper 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-04 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `56fbed78589c` · [字段定义](../../DATASET.md)*
