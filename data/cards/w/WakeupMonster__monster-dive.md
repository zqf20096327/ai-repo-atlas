# WakeupMonster/monster-dive

⭐ 4 · Swift · MIT · 推送 2026-12-20 · [GitHub](https://github.com/WakeupMonster/monster-dive) · 个人维护

**面向 Mac 用户的印地语/英语语音电脑操作助手**

macOS 原生 Swift 编写的语音控制助手：用户以 Hindi/English/Hinglish 说话，代理执行点击、打字、购物车填充、复制链接、写 Gmail 草稿、查航班、分屏窗口等操作，并在每次点击后回看屏幕校验结果。界面为可拖动的屏幕角色（Bit/Iron/Doctor Doom），按 ⌥ Space 按住说话。用户自带 Gemini API key（存于 Keychain），费用由 Google 直接收取；内建安全规则：不下单、不发邮件、不输入密码。以 .dmg 安装包分发，另可源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音执行点击/打字/购物/邮件草稿等操作，一次完成多任务
- 每次操作后回看屏幕校验并纠正
- Hindi/English/Hinglish 语音输入，自定义停用词
- 自带 Gemini key，Activity 页显示 token 与卢比成本估算

## 适用场景

- 用一句话完成购物车填充、链接复制、邮件草稿、查航班
- 通过语音控制窗口布局与系统设置
- 不想动手时让 AI 代替点击与打字

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Talk to your Mac in **Hindi, English or Hinglish**. Dive clicks, types, shops, searches and writes for you, while a 
> L12: Gemini Live
> L51: 2. **Connection → paste your Gemini API key** (get one free at Google AI Studio).

## 星数曲线

```mermaid
xychart-beta
    title "WakeupMonster/monster-dive 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `274667d0cd05` · [字段定义](../../DATASET.md)*
