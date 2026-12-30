# phy17/RoboSky

⭐ 97 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/phy17/RoboSky) · 个人维护

**让视觉语言模型实时操控机械臂的屏幕-键盘代理框架**

将机器人抽象为"cell"：渲染出带摄像头画面与状态条的电幕式屏幕，并把动作映射为键盘键（w/a/s/d 移动、g 抓取等），任何能读截图并回复按键的视觉语言模型都可零训练操控机械臂。动作词表沿用 Show-Harness，代理循环沿用 Opensky；提供 Isaac Lab X-Trainer 与零 GPU 排序仿真两种后端、v0.3 的 goto 指针动作与 --fast 流式按键。README 附多组已验证运行记录（含失败行）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 机器人以渲染屏幕+键盘暴露，一键一个动作单元，无需机器人专项训练
- cell 后端支持 Isaac Lab X-Trainer 与零 GPU 排序仿真
- v0.3 增加 goto(x,y) 指针动作，一次回复完成整个 pick 或 pick+place
- --fast 流式输出按键，模型仍在叙述时即开始执行

## 适用场景

- 用通用 VLM 零样本驱动机器臂做抓放任务
- 在仿真环境中评测多模态模型的实时操作能力
- 研究屏幕-键盘式代理循环在机器人上的迁移

## 场景标签

`模型评测` `多模态` · 领域:评测与运维

## 证据(README 行号)

> L27: RoboSky applies that loop to robot arms. The robot is exposed as a **cell**: a rendered screen
> L31: robot-specific training. The key vocabulary follows Show-Harness
> L36:     subgraph cell["Cell server (Python, on the GPU machine)"]

## 星数曲线

```mermaid
xychart-beta
    title "phy17/RoboSky 星数(近 10 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30"]
    y-axis "stars" 24 --> 103
    line [30, 33, 37, 48, 57, 65, 78, 89, 97, 97]
```

2026-12-18 30 → 2026-12-30 97（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `839d6a4176b2` · [字段定义](../../DATASET.md)*
