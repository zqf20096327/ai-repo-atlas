# StopBanning/wilco

⭐ 7 · Swift · MIT · 推送 2026-12-27 · [GitHub](https://github.com/StopBanning/wilco) · 个人维护

**无法用鼠标键盘者用语音操控 Mac 的辅助工具**

面向不能使用鼠标或键盘（或难以长时间使用）人群的 macOS 开源辅助工具：用户语音下达指令，Wilco 代替点击、输入、滚动与操作菜单，覆盖任意应用、窗口管理、自定义语音命令、唤醒词与停顿等待。核心推理由用户自选的 Claude（Claude Code）或 Gemini（Antigravity CLI）完成，语音识别在本地进行（Larynx 或 macOS 识别器），不经过 Wilco 服务器。内置安全机制：购买/发送/删除前需口头确认、禁止终端与密码管理器、随时停止。MIT 许可，提供 zip 安装包与安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音即指令：代替鼠标键盘完成点击、打字、滚动、菜单操作
- 支持 Claude（Claude Code）与 Gemini（Antigravity CLI）双后端，可语音切换
- 本地语音识别（Larynx/macOS），声音数据不离开 Mac
- 安全确认机制：敏感操作需口头 yes，禁开终端与密码管理器

## 适用场景

- 肢体障碍用户全程语音操作浏览器与应用（如查地图、下单）
- 免手操作管理窗口、标签页与系统设置
- 为残障用户定制专属语音命令（如"lights out"一键执行动作）

## 场景标签

`GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L3:  A free, open source Skydive alternative for people who can't use a mouse or keyboard. Say what you want done, and W
> L23: Wilco is made for people who can't use a mouse or keyboard, or can't use them for long. You talk; it looks at the a
> L28: Wilco is free, all of it, always.** The thinking is done by an AI you pick: Claude or Gemini. What that costs is be

## 星数曲线

```mermaid
xychart-beta
    title "StopBanning/wilco 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 8
    line [3, 7, 7]
```

2026-12-27 3 → 2027-01-01 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `21737b746822` · [字段定义](../../DATASET.md)*
