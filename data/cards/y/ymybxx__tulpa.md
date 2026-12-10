# ymybxx/tulpa

⭐ 16 · Python · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/ymybxx/tulpa) · [官网](https://github.com/ymybxx/tulpa/releases/latest) · 组织维护 · 中文 README

**桌面 AI 陪伴应用：看屏、听声、长期记忆、Live2D 形象**

基于 Electron 的桌面陪伴应用（Beta），由两部分组成：desktop/pet 桌面端负责 Live2D 渲染、聊天、设置与屏幕感知；本机启动的 Python 服务负责记忆、语音与陪伴决策。内置多层记忆系统，自述在 LongMemEval 上达 94%；导入任意 Live2D Cubism 模型后，由决策模型根据说话内容驱动眉眼、口型与身体动作，并支持一句话 AI 换装。AI 服务按用户自己账号计费，记忆与聊天记录保存在本机。提供 macOS（Apple 芯片）与 Windows 11 安装包，也可从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多层记忆系统：分层整理对话、事实、人物与关联，记忆可追溯原话并可删除
- 导入任意 Live2D 模型，说话时实时表情与口型，支持 AI 换装
- 屏幕与电脑声音感知，决策模型判断何时主动开口
- 对话中调用工具：网络搜索、Home Assistant 智能家居、Agent 任务

## 适用场景

- 桌面上有一个能长期记住我的 AI 伙伴陪我聊天
- 导入自己喜欢的 Live2D 模型做桌面陪伴角色
- 聊天中顺手查资料、控制智能家居设备

## 场景标签

`Agent 记忆` `语音 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3:  住在你桌面上的 AI 伙伴：记得你、看得懂你在做什么、随时陪你聊
> L45: **由 Jev 决策模型驱动。** TA 能看到你的屏幕、听到电脑里正在播放的声音，有自己的内心想法；Jev 持续判断此刻该不该开口、说什么，所以 TA 不是在等你提问，而是真的在陪着你。

## 星数曲线

```mermaid
xychart-beta
    title "ymybxx/tulpa 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 10 --> 17
    line [11, 16]
```

2026-12-09 11 → 2026-12-10 16（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `30dd88ff3460` · [字段定义](../../DATASET.md)*
