# nikitavovch/claude-gym-coach

⭐ 14 · JavaScript · MIT · 推送 2026-09-23 · [GitHub](https://github.com/nikitavovch/claude-gym-coach) · 个人维护

**Claude Code 力量训练教练插件：排计划、记录与复盘**

以 Claude Code 插件形式运行的私人力量教练：通过访谈生成训练计划，从历史数据写出当日训练内容并按杠铃片重量取整，支持自然语言口述记录、块末复盘（改动需逐条确认）、营养与技术问答、纸质笔记本照片导入、多运动员管理与 CSV 导出。数据全部以纯 markdown 存放在用户自有文件夹，脚本核验统计，不编造数值；含 PAR-Q+ 健康筛查、疼痛红绿灯与药物风险边界等限制规则。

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

- 训练计划、当日课表、口述记录、块末复盘覆盖完整训练周期
- 负载按用户实际杠铃片自动取整，统计经脚本核验、不生成无出处数值
- 纸质笔记本文本或照片导入并转写供核对
- 数据为纯 markdown 本地存储，可导出 CSV/JSON

## 适用场景

- 为自己生成并跟随一份力量/增肌训练计划
- 训练后口述记录组数重量并追踪个人纪录
- 用手机 Remote Control 在去健身房路上排课、出门时记录
- 把纸质训练日志数字化为结构化文件

## 场景标签

 · 领域:健康健身/AI 应用

## 证据(README 行号)

> L9: **A personal strength coach for Claude Code.**
> L33: - **Designs your programme with you.** A short interview — goal, training
> L120: From then on the cycle is two commands: `/coach:plan` before the gym,

## 星数曲线

```mermaid
xychart-beta
    title "nikitavovch/claude-gym-coach 星数(近 6 点)"
    x-axis ["2026-10-31", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-31", "2027-01-02"]
    y-axis "stars" 4 --> 15
    line [5, 10, 12, 13, 14, 14]
```

2026-10-31 5 → 2027-01-02 14（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `e095d7f030d1` · [字段定义](../../DATASET.md)*
