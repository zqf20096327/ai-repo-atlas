# rody8708/zendrhax-link

⭐ 8 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/rody8708/zendrhax-link) · 个人维护

**社区应用：把 Windows PC 变成 Muse 代理可用的设备**

面向拥有 Muse 账号的 Windows 用户：通过 Meta 官方 Gadget SDK 让 Muse 代理在 PC 上执行动作，包括运行命令、以编码代理方式读写文件（改动前自动备份、可一键撤销）、查看屏幕并操作鼠标键盘、监听 PC 事件。核心机制是分级权限控制：每类动作可设为禁止/每次询问/直接放行，提供预设配置档、项目级权限、不可逆操作强制询问、绿框提示与完整活动日志。需 Windows 10/11、Muse 手机应用与 SDK token，配对借道 WSL 完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每类动作三级权限（禁止/询问/放行）与预设配置档切换
- 文件改动前自动备份，Activity 中可一键撤销
- 不可逆操作（格式化磁盘、删注册表等）强制询问
- 通过 WSL+usbipd-win 完成蓝牙配对，无需自建服务器

## 适用场景

- 让 Muse 代理代替我在 PC 上跑命令和整理项目文件
- 远程通过手机聊天批准代理在电脑上的操作
- 用屏幕识别与鼠标键盘控制让代理操作桌面程序

## 场景标签

`GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L10: You talk to Muse as usual, from your phone or from the app, and Muse works on
> L14: It does not replace Muse: Muse is still the agent. This app only gives it the
> L61: This app lets an AI use your PC: run commands, change files, see the screen

## 星数曲线

```mermaid
xychart-beta
    title "rody8708/zendrhax-link 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-20", "2026-12-26"]
    y-axis "stars" 2 --> 9
    line [3, 7, 8, 8]
```

2026-12-16 3 → 2026-12-26 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `d59d0e38eaf9` · [字段定义](../../DATASET.md)*
