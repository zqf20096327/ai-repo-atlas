# piepiaspace/effect-tavern

⭐ 4 · TypeScript · 推送 2026-12-07 · [GitHub](https://github.com/piepiaspace/effect-tavern) · [官网](https://tavern.piepia.space) · 个人维护 · 中文 README

**面向 AI 角色扮演与交互叙事的桌面/Android 应用与全栈宿主**

Effect Tavern 是面向 AI 角色扮演与交互式小说的应用与全栈运行时：代码负责回合流转、带种子掷骰、状态结算与剧情门控，模型负责叙事与提取。卡片采用声明式 YAML/JSON，支持零 Token 离线校验、提示词预览与场景测试；时间轴以不可变树实现回溯与分支，分支间同步世界状态与记忆。明确不兼容 SillyTavern。提供 macOS/Windows/Linux/Android 安装包，命令行、Termux 与无头自托管共享同一引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代码掌控回合流转、带种子掷骰、状态结算与剧情门控
- 不可变树时间轴，支持回溯、重抽、改写与分叉
- 声明式 YAML/JSON 卡片，零 Token 离线校验与场景测试
- 桌面/Android 应用与 CLI、Termux、无头自托管共享同一底层引擎

## 适用场景

- 在桌面或 Android 上进行 AI 角色扮演游玩
- 用声明式卡片构建可版本管理的交互叙事世界
- 自托管无头服务运行角色扮演引擎

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: 面向 AI 角色扮演与交互叙事的新一代应用与全栈宿主。
> L22: - **确定性世界，纯粹叙事。** 代码掌控回合流转、带种子的掷骰、状态结算与剧情门控。正文只管写好故事，不再往小说里硬塞状态栏，也不靠正则脚本做手术。
> L42: **2 · 启动并连接模型。** 打开应用（或运行 `tavern start`），在 **设置 → 模型提供商** 中配置端点与密钥。

## 星数曲线

```mermaid
xychart-beta
    title "piepiaspace/effect-tavern 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-08"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-04 4 → 2026-12-08 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `bded70db90b1` · [字段定义](../../DATASET.md)*
