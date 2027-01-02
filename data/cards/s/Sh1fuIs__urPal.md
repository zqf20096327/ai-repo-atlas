# Sh1fuIs/urPal

⭐ 24 · Python · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Sh1fuIs/urPal) · [官网](https://github.com/Sh1fuIs/urPal/releases/latest) · 个人维护

**Windows 桌面 AI 操作助手：双代理并排执行网页任务**

面向 Windows 终端用户的桌面自动化助手：通过用户自己的 Gemini API key 调用 Gemini Live，一个模型同时完成听音、看窗口与决定点击。支持双代理各占一个浏览器窗口并排比价，语音中途改指令时一个代理继续、另一个切换目标。机制上先向 Windows 读取按钮名称/类型/位置再按名称操作，无障碍信息缺失时自行读屏识别；发送/购买/删除前弹出确认卡。限制：仅 Windows、未代码签名、免费 key 的数据会提交给 Google。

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

- 双代理并行：两个 Gemini Live 会话各控一个浏览器窗口，语音可中途重定向其一
- 先向 Windows 读取控件名称与位置再按名点击，鼠标多数时候不被占用
- 无法从 Windows 获取信息的应用/游戏，改用自行读屏找词与按钮
- 发送/发布/购买/删除等操作弹出确认卡等待用户批准

## 适用场景

- 在两个电商网站上并排比较同一商品的页面信息
- 语音口述任务让代理在 Windows 应用和浏览器里代为操作
- 一边自己干活一边让代理后台跑网页任务

## 场景标签

`多智能体` `GUI 自动化` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Tell Fast urPal what you need. Watch it work across your Windows apps.
> L71: Many screen agents look at a picture, guess where a button is, and move your mouse there. **Fast urPal asks Windows
> L103: You talk, and one model does everything: **Gemini 3.8 Live** hears you, sees the window and decides what to press.

## 星数曲线

```mermaid
xychart-beta
    title "Sh1fuIs/urPal 星数(近 11 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 5 --> 25
    line [6, 8, 12, 13, 15, 18, 19, 20, 23, 24, 24]
```

2026-12-14 6 → 2027-01-02 24（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7a68afee5874` · [字段定义](../../DATASET.md)*
