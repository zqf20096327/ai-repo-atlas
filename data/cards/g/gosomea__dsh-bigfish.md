# gosomea/dsh-bigfish

⭐ 33 · TypeScript · NOASSERTION · 推送 2026-11-12 · [GitHub](https://github.com/gosomea/dsh-bigfish) · [官网](https://www.npmjs.com/package/dsh-bigfish) · 个人维护 · 中文 README

**DeepSeek Harness Web 的桌面宠物插件：陪伴等待中的用户**

装在 DeepSeek Harness（DSH）Web 界面里的可拖动虚拟宠物插件：按任务状态（等待、输出、工具执行、需确认、完成）切换 101 类动画动作，气泡显示工具状态与可编辑台词；输出速度按 provider/model 分别学习节奏，鞭策动作可关闭。支持替换 .dshpet 角色包，并附带 pet-maker Skill 供 Agent 协助制作角色。普通动画不调用模型，可选智能管家功能默认关闭。经 dsh plugin 命令从 npm 安装，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 101 类动画动作覆盖等待、输出、工具执行与完成等任务状态
- 按 provider/model/推理配置分别学习输出速度节奏（约 20～400 tok/s）
- 支持 .dshpet 角色包替换与 160 句可编辑台词
- 附带 dsh-bigfish-pet-maker Skill 制作角色包

## 适用场景

- 在 DSH Web 界面等 Agent 干活时有动画陪伴
- 用 pet-maker Skill 让 Agent 帮忙制作自定义宠物角色
- 为工具执行、等待确认等状态配置专属提示台词

## 场景标签

 · 领域:开发工具/桌宠插件

## 证据(README 行号)

> L7: 一个装在 **DeepSeek Harness Web** 里的可拖动宠物，支持替换角色、制作动作和自定义台词。
> L63: > GIF 来自插件实际 Canvas 动作预览，按六个关键姿态采样；展示翻牌 → 分饼干 → 折纸鱼 → 找线索 → 画画 → 庆祝。任务演示没有调用模型，也没有录制聊天内容。
> L227: - **可选智能管家**：多会话任务本、有限的工具执行事实与公开结果短摘、来源记忆、共享预算和额度不足提醒。智能默认关闭，启用后额外消耗模型 token；普通陪伴不调用模型。工具成功不会被当作整个任务完成，详情见理解范围。

## 星数曲线

```mermaid
xychart-beta
    title "gosomea/dsh-bigfish 星数(近 10 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-16", "2026-11-23", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-08"]
    y-axis "stars" 15 --> 34
    line [16, 25, 27, 28, 29, 30, 31, 32, 33, 33]
```

2026-11-08 16 → 2026-12-08 33（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b35553b26749` · [字段定义](../../DATASET.md)*
