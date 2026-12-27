# Sh1fuIs/urPal

⭐ 23 · Python · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/Sh1fuIs/urPal) · [官网](https://github.com/Sh1fuIs/urPal/releases/latest) · 个人维护

**Windows 桌面 AI 代理：语音指挥两个代理并行操作应用与浏览器**

开源（GPL-3.0）的 Windows 桌面代理工具，用户用自己的 Gemini API key 驱动：可同时运行两个代理，各自在浏览器窗口中执行网页任务（如跨电商比价），语音可中途重定向其中一个而不打断另一个。通过向 Windows 读取控件名称、类型与位置来定位按钮，按控件类型选择按压方式；发送/发布/购买/删除前弹出卡片等待用户确认；任务结束后由第二个 Gemini 会话自查结果。提供 Windows 安装包，无需管理员权限，尚未代码签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双代理并行的浏览器任务，语音可中途重定向其一
- 读取 Windows 控件名称与位置定位按钮，多数操作不占用鼠标
- 发送/购买/删除类操作弹出卡片等待用户确认
- 长任务后由第二个 Gemini 会话核对执行结果

## 适用场景

- 在 Amazon 与 Flipkart 等站点间并排比价
- 语音下达任务并中途改道，如换一家商店继续查
- 让代理在记事本、计算器、画图等 Windows 应用中代为操作

## 场景标签

`多智能体` `GUI 自动化` `AI 助手` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Tell Fast urPal what you need. Watch it work across your Windows apps.
> L27: Ask Fast urPal to compare the same headphones on Amazon India and Flipkart. Each agent gets a browser window and a 
> L101: You talk, and one model does everything: **Gemini 3.8 Live** hears you, sees the window and decides what to press.

## 星数曲线

```mermaid
xychart-beta
    title "Sh1fuIs/urPal 星数(近 9 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 5 --> 24
    line [6, 8, 12, 13, 15, 18, 19, 20, 23]
```

2026-12-14 6 → 2026-12-27 23（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d0386498c4ee` · [字段定义](../../DATASET.md)*
