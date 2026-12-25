# Asynchronousx/HAIDES

⭐ 4 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Asynchronousx/HAIDES) · 个人维护

**把多个 Claude Code 会话收进一个窗口管理的桌面应用**

HAIDES 是一个 Linux x86_64 桌面应用，将多个编码 CLI 会话集中到一个窗口：左侧列表显示每个会话的状态（working/ready/needs approval），支持过滤、固定、重命名，可把已在其他终端运行的会话迁入。每个会话运行用户自己的 Claude Code（不改写配置），提供 Diff 查看、文件路径点击打开、关闭窗口后会话继续运行、用量条显示上下文与配额。依赖用户已安装并登录 Claude Code；macOS 与 Windows 尚未提供。设计参考了注意力与中断相关研究文献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多会话统一列表：状态标记、通知提醒、Ctrl+Tab 切换
- 运行用户自有的 Claude Code，不改写其配置，可迁入已有会话
- 每会话 Diff 查看与文件路径一键打开
- deb/rpm/AppImage 三种 Linux 安装包，附带 SHA256SUMS 校验

## 适用场景

- 同时运行多个编码会话并跟踪哪个需要我处理
- 关闭窗口后保持会话在后台继续运行
- 查看每个会话改动了哪些文件

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L7: Run many coding sessions at once: see which one needs you, switch, type, and close the window without losing any.
> L26: HAIDES puts them in one window. Each session runs your own coding CLI, unmodified, in its own terminal, and the lis
> L196: HAIDES lists and drives the sessions of Claude Code, so Claude Code must be installed and **signed in with your ow

## 星数曲线

```mermaid
xychart-beta
    title "Asynchronousx/HAIDES 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-23 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `d9365e699ec7` · [字段定义](../../DATASET.md)*
