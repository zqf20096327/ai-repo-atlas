# that-sky-project/that-sky-companionAI

⭐ 21 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/that-sky-project/that-sky-companionAI) · 个人维护 · 中文 README

**光遇桌面陪伴客户端：小光对话、协议通信与地图导航**

面向光遇玩家的小光（XiaoGuang）桌面陪伴客户端，把大模型对话、游戏协议通信和本地地图导航接在一起。聊天以 `/` 指令触发，本地规则处理换图与状态查询，语义识别请求交给 OpenAI 兼容接口或 Anthropic Messages 适配层，工具调用由本地函数执行。寻路放在独立 Node.js 进程，用 Recast/Detour 做导航、Rapier 做碰撞。身份验证由独立的私有服务承担，不在本仓库内，授权密钥需通过 QQ 群或邮件获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型适配层支持 OpenAI 兼容接口与 Anthropic Messages，工具调用交本地函数处理
- 独立 Node.js 进程承担寻路与碰撞，Recast/Detour 导航、Rapier 碰撞
- 从 APK 读取网格与场景配置，生成本地碰撞几何与导航数据
- 桌面窗口用 pywebview，Windows 依赖 WebView2

## 适用场景

- 在光遇里用自然语言指令让小光跟随、互动、带路
- 与桌面虚拟陪伴角色进行人设化对话
- 自建验证登录服务并对接客户端适配层

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: 小光的桌面客户端，将大模型对话、光遇协议通信和本地地图导航接在一起。聊天、动作执行和移动控制各自独立：模型负责理解请求，客户端负责维护游戏状态并执行动作。
> L17: 带人换图、明确互动指令和游戏状态查询优先走本地规则；需要语义识别的请求再交给模型处理。模型适配层支持 OpenAI 兼容接口和 Anthropic Messages，返回的工具调用交给本地处理函数，不把模型文本直接当作游戏数据包发

## 星数曲线

```mermaid
xychart-beta
    title "that-sky-project/that-sky-companionAI 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-12-18 19 → 2026-12-26 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `15f26da70804` · [字段定义](../../DATASET.md)*
