# TseringYuu/anyviz

⭐ 62 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/TseringYuu/anyviz) · [官网](https://anyviz.aiware.store) · 个人维护 · 中文 README

**为编码 agent 提供数据可视化技能与图表选型指导**

AnyViz 以 AI 助手技能（skill）形式分发：用户提供数据、问题与受众，由 agent 判断是否需要图表，并按其指导完成图表类型选择、用项目内已有工具（如 D3/ECharts）绘制及解释选择，用户无需自行编写图表配置。安装方式为把 llms.txt 链接粘贴给助手，或 git clone 仓库后运行 install.sh；无需 Node.js 或 Python，安装后需重启 agent。MIT 许可。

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

- 以 llms.txt 链接方式安装到 AI 助手的技能
- 支持 git clone 后经 install.sh 安装（macOS/Linux，含 Windows PowerShell 说明）
- 无需 Node.js 或 Python 运行环境
- 主题标签含 D3、ECharts 与色盲友好设计

## 适用场景

- 让编码 agent 在项目里直接生成数据可视化图表
- 为不同受众选择合适的图表类型而无需手写配置

## 场景标签

`编码 Agent` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: Give your agent the data, the question and the audience. Leave it to the agent to decide whether a chart would help.
> L15: Paste this into your AI assistant:

## 星数曲线

```mermaid
xychart-beta
    title "TseringYuu/anyviz 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-10", "2026-11-20", "2026-12-05"]
    y-axis "stars" 59 --> 63
    line [60, 61, 62, 62]
```

2026-11-02 60 → 2026-12-05 62（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `29022f9d26a5` · [字段定义](../../DATASET.md)*
