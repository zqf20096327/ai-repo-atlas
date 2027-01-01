# leviathofnoesia/blood-rain

⭐ 4 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/leviathofnoesia/blood-rain) · 个人维护

**给 Windows 用户的屏幕视觉操作 Agent 应用：看屏幕、点、打字替你用电脑**

一个面向 Windows 的桌面应用（非库）：用户说或输入指令，应用读取屏幕内容并代替用户点击、打字、绘图，可执行"等待并重复"类持续指令；鼠标一动即让位，发送/购买/删除等风险操作前需确认。采用两模型结构：思考模型（Claude、ChatGPT 或任何 OpenAI 风格 tool calls 服务）负责理解与规划，快速模型（本地 Saccade 或云端 Jev）负责定位点击。全程需要网络（本地模型除外），仅支持 Windows 10 2004+/11，规则类指令仅支持英文。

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

- 屏幕视觉 Agent：看屏、点击、打字、绘图，支持连续会话式修改指令
- 双模型结构：本地 Saccade 引擎（单次屏幕定位约 33 ms）+ 思考模型
- 支持任意提供 OpenAI 风格 tool calls 的服务作为思考模型
- 风险操作前逐次确认，鼠标/键盘接管在 6 ms 内停止

## 适用场景

- 用自然语言圈选/修改屏幕上的 UI 元素
- 设置"当灯变绿就点开始"等持续等待型任务
- 让应用代玩点击类小游戏或代填表单发消息

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Our own open-source take on OpenAI's Skydive: an app for Windows that uses your computer for you.**
> L12: **An app, not a library.** You install it, choose who thinks for it, and press Ctrl+Shift+Space. There is nothing t

## 星数曲线

```mermaid
xychart-beta
    title "leviathofnoesia/blood-rain 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-28 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `edef343706b3` · [字段定义](../../DATASET.md)*
