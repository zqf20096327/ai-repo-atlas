# Gavri-dev/kAIhoot

⭐ 15 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Gavri-dev/kAIhoot) · [官网](https://github.com/Gavri-dev/kAIhoot/releases) · 个人维护

**Kahoot 实时自动答题助手：读题即调用 GPT 作答**

Chrome 扩展（MV3）与 iOS/Android 油猴脚本：拦截浏览器与 Kahoot 服务器的 WebSocket 连接获取题目，发送至用户自备的 OpenAI API key，返回后高亮、点击或通过 DOM/WS 提交答案。支持选择题、判断、多选、Pin-It 地图/图片、排序、滑块数值、开放作答等全部题型，图片题自动回退到视觉模型。无服务器、无账号，key 存于本地。前提是房主开启“在玩家设备显示题目”选项；官方声明仅供教育与研究用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拦截 WebSocket 获取题目，加载动画期间即提交答案
- 支持全部题型，含 Pin-It、排序、滑块与开放作答
- 使用用户自己的 OpenAI key，无中间服务器与遥测
- 答案带题目 id 校验，状态徽章区分 Answered/Rejected/未确认

## 适用场景

- 在 Kahoot 直播对局中实时获取各题型的 AI 答案
- 研究浏览器扩展的 WebSocket 拦截与 DOM 操作方式

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: ### AI-Powered Kahoot Bot Auto-Answer Chrome Extension
> L27: kAIhoot works on **every** question type Kahoot offers, answers in real-time during live games, and runs entirely o
> L138: When you join a Kahoot game, the extension intercepts the WebSocket connection between your browser and Kahoot's s

## 星数曲线

```mermaid
xychart-beta
    title "Gavri-dev/kAIhoot 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-22", "2026-12-31"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-02 14 → 2026-12-31 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `dde04f3e011c` · [字段定义](../../DATASET.md)*
