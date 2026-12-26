# yaroshevych/bypass

⭐ 28 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/yaroshevych/bypass) · 个人维护

**终端与离线 Web 的 KeePass 密码库管理器，支持 AI agent 取密**

本地优先的 KeePass (KDBX) 密钥管理工具，含两个形态：Bypass TUI 提供带键盘鼠标支持、10 套主题的终端界面，用于打开/创建 vault；Bypass Web 是单 HTML 文件的离线浏览器客户端，可查看编辑 vault。AI 相关机制为 agent 集成：通过 bypass:// 引用与 bypass run 命令，让 agent 运行需要密钥的脚本，密钥经环境变量注入而不进入 prompt 或命令行，需在 TUI 中批准，可按 agent 身份授予会话级权限。依赖 gokeepasslib、kdbxweb 等开源库实现加解密，每次写入自动保留备份（最近五个）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TUI 终端客户端：键盘鼠标支持、命令菜单与 10 套主题
- 单 HTML 文件离线 Web 客户端，默认只读可切换编辑
- bypass run 经环境变量向 agent 脚本注入密钥引用，不暴露于 prompt
- 每次写入生成备份，保留最近五个，并提示不受支持字段的丢失

## 适用场景

- 在终端中管理 KeePass vault 的日常增删查改
- 让 AI agent 运行部署脚本时安全取得所需密钥
- 在无网络环境下用浏览器离线查看/编辑密码库

## 场景标签

 · 领域:安全/密码管理工具

## 证据(README 行号)

> L3: **Modern, local secrets manager.**
> L44: ### Let agents run commands that need secrets
> L98: Bypass Web is a KeePass password manager in a single HTML file that can be downloaded locally and opened in any mod

## 星数曲线

```mermaid
xychart-beta
    title "yaroshevych/bypass 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-18", "2026-12-19", "2026-12-26"]
    y-axis "stars" 23 --> 29
    line [24, 26, 27, 28, 28]
```

2026-11-29 24 → 2026-12-26 28（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9846ac186624` · [字段定义](../../DATASET.md)*
