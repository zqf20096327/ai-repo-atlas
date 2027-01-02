# erusev/Dive

⭐ 28 · Swift · MIT · 推送 2026-12-23 · [GitHub](https://github.com/erusev/Dive) · 个人维护

**macOS 全本地语音控制 agent，开源模型执行操作**

面向 Apple silicon Mac 用户的完全本地化语音指令工具：按住右 Option 说出需求，本地运行的 Holo4 模型截屏后选择下一步动作（点击/输入），循环执行直到任务完成。可移动日历事件、在 Notes 写清单、切换深色模式。自述为概念验证，速度与准确度不及云端 agent；仅识别英文、只看主显示器，且会不经确认直接操作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 完全本地运行，请求与屏幕截图不离开本机
- Holo4 模型基于屏幕截图循环选择动作（点击/输入）
- 语音触发交互：按住右 Option 说话，Esc 停止
- 支持通过 DIVE_BASE_URL/DIVE_MODEL 更换服务器或模型

## 适用场景

- 用语音让 Mac 自动完成系统操作（如开深色模式）
- 让模型代为操作应用（如写备忘录清单）
- 在本地环境试验 computer-use agent 能力

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Dive is an open source, fully local alternative to Skydive for Mac. Say what you want, and Dive does it.
> L19: Dive sends your request and a screenshot to Holo4, an open model by H Company that runs locally on Llama. The model

## 星数曲线

```mermaid
xychart-beta
    title "erusev/Dive 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 29
    line [5, 10, 18, 26, 27, 27]
```

2026-12-24 5 → 2027-01-02 27（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f8b922f44da1` · [字段定义](../../DATASET.md)*
