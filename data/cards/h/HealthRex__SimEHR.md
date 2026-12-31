# HealthRex/SimEHR

⭐ 77 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/HealthRex/SimEHR) · [官网](https://healthrex.github.io/SimEHR/) · 组织维护

**为计算机操作 agent 提供高保真电子病历模拟评测环境**

SimEHR 构建一个模拟医生日常使用的电子病历（EHR）交互界面，供 computer-use agent 在接近真实临床工作条件下进行评测。界面包含患者摘要、病历审查、医嘱组合、自由文本笔记编辑器、In Basket 等活动与工作台，底层由统一患者模型驱动，所有操作记录审计日志。病历以 JSON 文件组织，支持用户按 schema 添加合成或去标识病历。附一个临床医生参与编写的演示任务（按保存产物评分）及 Claude Opus 5.5 与 GPT-6 Astra 的录制会话轨迹。基于 Next.js，通过 npm 安装运行；驱动录制会话的 harness 与基准（PhysicianBench-UI）随论文发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模拟 EHR 界面：活动、工作台、导航组件等，供 agent 通过截图观察、鼠标键盘操作
- 统一患者模型驱动所有视图，操作写入审计日志
- 病历以 JSON 文件组织，提供 schema 支持添加自定义合成/去标识病历
- 附带演示任务（按回复、笔记、医嘱等产物评分）与两个模型的录制会话轨迹

## 适用场景

- 在模拟临床界面中评测 computer-use agent 的操作能力
- 按演示任务的评分产物（回复/笔记/医嘱）衡量 agent 表现
- 添加自有合成或去标识病历构建新评测场景
- 回放录制轨迹查看 agent 每步的截图、动作与推理

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L4: physicians use every day. It exists so that computer-use agents can be evaluated under the conditions
> L85: scrolling; they never see the DOM, the data files or the rubrics. The harness that drove the recorded
> L90: PhysicianBench-UI, a benchmark of realistic, long-horizon, physician-authored clinical workflows in this

## 星数曲线

```mermaid
xychart-beta
    title "HealthRex/SimEHR 星数(近 6 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-28", "2026-12-31"]
    y-axis "stars" 72 --> 78
    line [73, 74, 75, 76, 77, 77]
```

2026-12-09 73 → 2026-12-31 77（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `600f45e776ca` · [字段定义](../../DATASET.md)*
